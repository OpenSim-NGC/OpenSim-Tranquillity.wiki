The index of this documentation is at [[Iains Documentation Skunkworks]].

> ***Under construction!***
>
> **Note**: As of this writing, all of this information is for the Robust server. There is overlap with the OpenSim server, and this documentation will cover that in time, as work on this continues.

## Starting The Server

There are two files which can be used to start the server. The preferred way is to start the server dll file (eg `dotnet Robust.dll`) directly.

The other way to start the server is an executable file. In Linux it is a regular ELF executable, and in Windows it is a regular PE executable. Both of them simply grab the dll file and hand it to dotnet.

## The Current Working Directory

The current working directory, called "the _pwd_" (after the Linux `pwd` command) is important in this software. When you start the server, the directory that command is given _from_ is the _pwd_. If you have the startup in a shell script, and that script changes directory before starting the server, _that_ directory is the _pwd_, not the one you started the script from. And also, not necessarily the directory the dll file is in.

Almost all relative paths provided in the configuration are relative to the _pwd_. Default paths for things not provided are often relative to the _pwd_.

For example, by default the server expects to find a Robust.ini file in the _pwd_. It also expects the Robust.dll.config file to be in the _pwd_ (**not** in the executable's directory). The various dll files mentioned in the `[ServiceList]` config section are assumed by default to be in the _pwd_.

However, some things ignore the _pwd_ and, instead, make relative paths relative to the executable. Log4Net does this. It ignores the _pwd_ and the file appenders specified in the Robust.dll.config put the files in the same directory as the executable.

## Configuration Source

The _configuration source_ is the file or web stream that the server gets its configuration from. If the `-i` command line switch is not provided, this defaults to an INI file in the _pwd_ with the same base name as the executable. So, in a default build, it defaults to `Robust.ini` in the _pwd_.

If the `-i` command line switch is provided, it is either an URL or a pathname. If the pathname is relative, it is relative to the _pwd_.

If the source is a file, it is expected to be in the INI file format. If it is an URL, it is expected to be an XML stream.

## Command Line Switches

These can also be set in the configuration source (except for `--i`) in the `[Startup]` section. The command line switches override the ini file contents.

* `-i` Specifies where to retrieve the main configuration from. It can be a pathname for a file in the local file system, or it can be an URL.
  * If it is an URL, the _scheme_ must be `http:` or `https:`.
  * **Default:** If this switch is not specified, the default is a local file with the same name as the executable with the extension (if any) replaced by `.ini` in the _pwd_. This file is expected to be in the INI format.
* `-p` (Startup|prompt) This is the text of the prompt in the command console.
  * **Default:** If not specified, the prompt is `R.O.B.U.S.T.`
* `-c` (Startup|console) This is the console type. Options are `local`, `basic`, `rest`, and `mock`.
  * **Default**: `local`.
* `-l` (Startup|logfile)
* `-g` (Startup|logconfig) The location of the Log4Net configuation.
  * **Default**: A file called 'Robust.dll.config' in the _pwd_.

## Environment variables

If there is a section called `[Environment]` it lists environment variables to be added to the configuration. They are added to this section in the merged configuration.

All properties in this section are added to the merged configuration.
* If an environment variable exists with that name, its value (at application initialization time) is put in the merged configuration for that property.
* If no environment variable exists, the property's value in the merged config is the empty string.

