**Welcome to OpenSim-NGC Tranquillity**

OpenSimulator is an open source multi-platform, multi-user 3D application server. It can be used to create a virtual environment (or world) which can be accessed through a variety of clients, on multiple protocols, see [[Connecting]]. Optional [[Hypergrid]] allow users to visit other OpenSimulator installations across the web from their 'home' installation or grid. In this way, it is the basis of a nascent distributed Metaverse.

The OpenSim-NGC project is designed to be different from OpenSimulator Core in a couple of important ways.  We place an emphasis on quality and security testing of our code.   This is built into our development process, so the team gets continuous feedback on how we're doing in that regard.  The security focus is especially important and feeds into another "project" we're developing.  The [[Trusted HyperGrid]] is a set of policies and practices that grid owners have adopted to ensure residents and content creators are as protected as we can possibly make them through both process and technology.

**History**

NGC Tranquillity was started for 2 purposes.  Firstly to share the work I had put in on my own grid software (for Utopia Skye Grid) and do it in a way that tracked Core but added additional work to insure quality and performance. My intention was to track Core but add in some additional things where we could make improvements, making those changes available upstream as well.

Secondly OpenSim NGC was to be the technical basis for the work we were doing on the [[Trusted HyperGrid]].  Anytime you open a port to the internet for a networked services like OpenSimimulator is there are a host of issues that come along with it.  Personally I feel that Core has largely kicked that can down the road and so I wanted to provide a more secure  platform.  Also since OpenSimulator is providing asset storage for artistic content for the grid its serving its important that IP laws are both observed and supported via the software.  Not only is this not the case for Core software but I personally feel that development on Core has helped to cultivate a culture where IP theft and IP rights are frequently violated.  I wanted to do better.

I first spoke publicly about NGC and the Trusted Grid at OSCON 2022.  The response was all over the map. Some people loved it, others felt it was just divisive and the work should be done in Core.  Again remember that NGC up until recently (end of 2023) was mostly Core with the extra testing and curation.  I can also say that attempts were made to collaborate without any kind of serious success.  I have a long history with OpenSimulator going back to early days at InWorldz LLC and the lack of collaboration has been consistent since then.  I know others have had similar experiences.

I guess I think its important to say that if you use NGC software the Trusted Grid philosophy comes with it.  For the next major release in 2024 I will almost certainly add a license for the software that indemnifies the developers of any illegal/improper use and says that you understand that the IP stored in the system comes with a legal responsibility to protect it. That you wont do anything to subvert that right with the software.  That would include things like enabling god mode, providing OARs or IARs that are unfiltered, etc.

Up through the December 2023 release we've largely worked on these goals: curated Core and added in a few features that increase performance and compatibility with SL (which should be considered a sub-goal of the project).  Examples of the changes include the switch to the Pomelo MySQL connector and a fully implemented and tested SL compatible LinkSetData implementation.   In both cases Core was made aware of these changes and chose not to use them.   

**What is Tranquillity**

OpenSimulator allows virtual world developers to customize their worlds using the technologies they feel work best - we've designed the framework to be easily extensible. OpenSimulator is written in [[C#]](http://www.ecma-international.org/publications/standards/Ecma-334.htm), running both on Windows over the [[.NET Framework]](http://www.microsoft.com/net) and on Unix-like machines over the [[Mono]](http://www.mono-project.com) framework. The source code is released under a [[BSD License]](https://opensource.org/license/bsd-3-clause), a commercially friendly license to embed OpenSimulator in products. If you want to know about our development history, see [[History]].

OpenSimulator can be used to simulate virtual environments similar to [http://www.secondlifegrid.net Second Life™]. However, OpenSimulator does not aim to become a clone of the Second Life server platform. Rather, the project aims to enable innovative feature development for virtual environments and the Metaverse at large.

**Features**

* Supports online, multi-user 3D environments as small as 1 simulator or as large as thousands of simulators.
* Supports 3D virtual spaces of variable size.
* Supports multiple clients and protocols - access the same world at the same time via multiple protocols.
* Supports realtime, simulator side, Physics Simulation.
* Supports clients that create 3D content in real time. 
* Supports inworld scripting using LSL/OSSL.
* Provides unlimited ability to customize virtual world applications through the use of [[IRegionModule|scene modules]].

**Running an OpenSimulator-Based World**

* [[Downloading OpenSimulator]]
* [[Required Dependencies]]
* [[Building OpenSimulator]]
* [[Configuring and Running OpenSimulator]]
* [[Server Commands]]
* [[Frequently Asked Questions]]

**Participating in the OpenSimulator Community**

OpenSimulator is an [http://en.wikipedia.org/wiki/Open_source open source] project, and is powered by the community members that devote time and energy to the effort.  There are many ways to participate and contribute to the community:
* Participate via [[Discord]].  There are channels for users and developers.
* Participate via the [[Discussion]](https://github.com/orgs/OpenSim-NGC/discussions) section on Github.
* [[Contribute to this wiki|WikiStructure]], making the OpenSimulator NGC documentation even better.
* Report [[bugs]] or submit code to project via a [[pull request]]. If you're submitting code, please read through the [[Contributions Policy]] before starting.
* Participate to open content creation for OpenSimulator. More details at [[Artist Home]].