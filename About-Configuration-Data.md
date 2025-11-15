The index of this documentation is at [[Iains Documentation Skunkworks]].

NGC takes configuration data from two possible sources:

* Text files in the local filesystem. They are in the INI file format.
* XML streams from the net.

## Contents

Configuration data is a collection of _sections_. Within each section is a list of _properties_. A property has a _name_ and a _value_.

Sections are used to group logically related properties together, so the main configuration has sections like "Startup" and "Network" and so on.

Properties are key-value pairs. A _property name_ is often just the name of a property, especially when the relevant section is assumed, or otherwise known.

**Note**: If two properties in two different sections have the same name, they are **not** the same property! The "port" property in section "A" is a different property from the "port" property in section "B".

### Ordering of contents within configuration files/streams

The order of sections is irrelevant.

The order of properties in sections is _largely_ irrelevant. For the most part, the server code simply refers to sections and proerties within them by name. But (and this is a _big_ but) the order of properties in some sections is important. An example is the `[ServiceList]` section in the main server configuration. The service plugins are loaded in the order the properties appear in the section. Some services assume that other services have already been loaded, and will fail to load if these prerequisites have not been loaded and started.

### Including other configuration sources

Any property that begins with `Include-` is an include directive. Because all properties in a section must have unique names, you need to tack something on to the name if you're having more than one include in a section.

The property value is the configuration source. It is either a pathname or an URL.

Relative pathnames are relative to the _pwd_. [See pwd explanation](Start-The-Server#the-current-working-directory), not the application assembly directory, not the directory of the including configuration file/stream.

URLs must have either `http:` or `https:` as the scheme.

Local files are expected to be in the INI format. URLs are expected to point to network resources that serve up XML.

The pathname can include wildcards, so one include directive can refer to multiple INI files.

Data can be included from both INI files and XML streams. XML sources can be included from INI files, and vice versa. For example, a central config can be provided by a server on the network, and that data can include INI files, allowing each client machine to have its own config file(s).

#### Inclusion Sequence

> **NOTE:** If you are a programmer in a language that has source inclusion (e.g. `#include "file.h"` in C, or include directives in m4, etc), _note bene_ you will need antacids. Or a new keyboard and facial reconstructive surgery.
>
> The sequence in which configuration files/streams are read (and final values of properties in the merged configuration) is *not what you expect!* Configuration files/streams are **not** included at the point of the `Include-xxx` directive! They are merged in later.

**Step One:**
* The initial configuration is read in. By default this is `Robust.ini` or `OpenSim.ini` but can be overridden with the `-i` command line option.
* This configuration's identifier (either URL or absolute pathname) is added to a newly created list.
* A _cursor_ is set to point to this entry.

**Step Two:** Include the includes. This loops until no new configuration files/streams are left on the list.
* Add new inclusions to the include list:
  * Scan through the _entire_ merged configuration for `Include-xxx` directives.
  * For each directive, parse it to a single URL, a single absolute pathname, or a list of absolute pathnames (if the directive had wildcards).
    * For each configuration identifier in that list, check if it already exists in the include list created in Step One. If it does not, add it to the end of the list.
  * If no new configuration identifiers were added to this list, break out of Step Two.
* Load all new inclusions:
  * Advance the cursor. If if falls off the end, go back to the start of Step Two.
  * Load the configuration file/stream.
  * Merge it into the merged configuration.
* Rinse and repeat Step Two.

The order in which the files/streams are loaded _is_ fully deterministic, but you have to read _every one_ to figure out what the order is. The fact that the ordering of reading is different from every other computer language on the planet (except maybe for COBOL or JCL) can be very surprising. "But I set property X _after_ the include directive! Why is the included file overriding my setting?"

If a property is specified in more than one configuration file/stream, the _last one loaded_ is the value that gets into the merged configuration.

> /me hands you a towel for your face and a shopvac for your keyboard...

### Macros

The library used by NGC (called [Nini](https://github.com/bmatzelle/nini)) supports macros. Macros are ways to substitute text, provided by a property elsewhere in the configuration. A macro invocation is a property name, inside curly braces, preceded by a dollar sign. This property name could either be a naked name, in which case it refers to a property in _this_ section, or it could be a section name and a property name separated by a pipe character, in which case it refers to a property in _the named section_.

> **Warning:** As of this writing (June 5, 2025) if you have a macro that refers to a property in _this_ section (no section name plus pipe), for example `${PrivatePort}`, in a section that _does not define_ that property, the server will **crash** (tinkle).
>
> Quick note (as of November 15, 2025): The develop-future branch is moving away from Nini to the regular dotnet configuration reader (Microsoft.Extensions.Configuration). I don't currently know what this means for the substitution macros.

This macro facility is the reason for the `[Const]` section in the main ini files (Robust.ini and OpenSim.ini). This section is never referenced in the code, but it is used in macros throughout the rest of the configuration for things that are used repeatedly like, say, the private TCP/UDP port you have chosen for your server/grid on the main base URL. 

For example:

```ini
[Const]
BaseHostname = "127.0.0.1"

[SomeOtherSection]
; This macro invocation refers to the BaseHostname property in the Const section:
BaseURL = "http://${Const|BaseHostname}"
```

In this example, the macro refers to the property earlier, and that property's value is substituted for the macro invocation. So the value of `BaseURL` becomes `"http://127.0.0.1"`.

## Full Loading Sequence

* First, the main configuration source is loaded.
* Includes are processed and the contents merged into the internal configuration data.
* If there is an `[Environment]` section, process environment variables.
* Macros are expanded.
* Finally, command line switches are merged into the configuration, overriding anything in the loaded sources.

**Note**: Because macros are processed _after_ includes, they cannot be used inside include directives.

## Data Formats

Files in the local filesystem are expected to be in the [INI](https://en.wikipedia.org/wiki/INI_file) file format. This venerable configuration file format dates back into the mists of time, discovered in the depths of Colossal Cave in a room near the battery vending machine, shortly after Don Woods caused the removal of the lunch room.

URLs point to network resources that are expected to provide an XML stream. This is an ad-hoc schema that is essentially an XML-ification of the INI file format.

### INI file format

Sections are started by the section name between square brackets on a line by itself. The start of another section (or the end of the file) ends the current section.

Properties are the property name and the property value, separated by an equals sign.

Comments are lines that start with a semicolon.

Example:

```ini
; This is a comment
; The following is a section header
[Startup]
; The following is a property
console = "rest"
```

### XML format

This data is an ad-hoc XML schema. There is no XML declaration. So there is no `<?xml version="1.0" ?>` line at the top of the file.

The root element is `<Nini>`. 

Sections are in `<Section>` elements. The value of the `Name` attribute is the section name. All sections are direct children of the `<Nini>` element. There is no nesting of sections.

Properties are in `<Key>` elements. The value of the `Name` is the property name. The value of the `Value` attribute is the property value. All `<Key>` elements are children of a `<Section>` element. There are no free-floating properties, all have to belong to a section.

Comments are standard XML comments.

Example (equivalent to the INI example above):

```xml
<!-- comment -->
<Nini>
    <Section Name="Startup">
        <Key Name="console" Value="rest" />
    </Section>
</Nini>
```
