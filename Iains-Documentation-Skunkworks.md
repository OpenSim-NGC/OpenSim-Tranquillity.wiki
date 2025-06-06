So, I'm, uh, Iain. I've been around SL since fall 2007. Followed friends to Kitely in 2013. I was interested in trying to figure out how OpenSim works and maybe help out way back when it was somewhat newer, but was scared off that I didn't know C# and it looked like a big blob of code.

A little while ago, I inherited a web app, Java on Spring Framework, and stuff, which is now 120KLOC of Java and JavaScript. So NGC isn't so scary anymore, lol. And C# has a lot in common with Java, at least in concepts if not syntax.

One thing that has always irritated me is lack of documentation. Or worse, out-of-date documentation.

Most of the dox out there for OS are either out of date, entirely missing, or of a technical nature that assumes you have read the source code.

Expository or explanatory material? Forgedaboutit.

So here we are.

## Use The Source, Luke!

I have been perusing the source code to NGC, currently hotfix-0.9.3.9208, and spooling out from my ball of yarn as I go. From that, I'm putting together some findings as I go.

* INI file sections and their contents (XML too, for networked configuration).
* Files stored/read/used by the server (eg certificates for TLS).
* Console commands

There will be more as I dig deeper. Other things like what URLs access what things. What is public, what is a "capability." For URLs, what actually is communicated (text? LLSD? what?), and over what communications channel (TCP? UDP?).

## Doornail or Coffin Nail?

In addition to reference material, I'm also writing expository material. I remember throwing my Mother's prized edition of _A Christmas Carol_ across the room after what felt like 500 pages of ponderous pontification on whether the phrase "Marley was as dead as a doornail" was descriptive enough, and should we say "coffin nail" because that evokes more deadness, and blah blah blah. When I saw _Monty Python's King Arthur and the Holy Grail_ and got to the "get on with it!!!" scene at Castle Anthrax it all came back to me.

But... Some exposition is required. I'll be including some in the skunkworks. Information that doesn't seem to be available anywhere.

For example, there seems to be an expectation in documentation in some places that everyone knows what an INI file is. Sure, but NGC (and OS) adds a feature where configs can include other configs. And the library that NGC (and OS) uses to read and parse INI files adds primitive macro substitution, which is why the "Const" section exists in Robust.ini and OpenSim.ini. And configs retrieved from URLs are in XML.

## Meet the Skunks

This list of pages will grow as I dig through the source and document what I find. I will try hard to keep implementation details out of the mix, to an extent. I'm primarily interested in what config stuff makes the servers do, commands that various modules and plugins add to the console, and eventually what URLs are available and what they do.

[[About Configuration Data]]

An intro to configuration files/streams. On local disk they are INI files. In streams, they are XML formatted data. This doc talks about what they contain, how they are loaded, and stuff like that.

[[Start The Server]]

A brief note on starting the server, command line args, and where the server looks for or writes some files by default.

## A Footnote: Extended Extended Backus-Naur Form

Yes, you get two extensions for the price of one! I'll be using [Extended Backus-Naur Form](https://en.wikipedia.org/wiki/Extended_Backus%E2%80%93Naur_form) (or simply EBNF) plus a couple of extensions for some descriptions in this skunkworks.

Most of the configuration and other data is simple unstructured flat text, or things "everyone knows" the format of, like URLs, but there are some bits that are not. For those, extended EBNF.

EBNF is intended for flat text files, but we have Markdown here. So, literals will be **bold** and non-terminals will be _italicized_ rather than quoted for literals and inside angle brackets for non-terminals.

EBNF is nearly the simplest way to describe structured text. The simplest may be [Railroad Diagrams](https://en.wikipedia.org/wiki/Syntax_diagram) AKA Syntax Diagrams which (I think) predate BNF, but EEBNF is easier to type in Markdown.
