A software [**system**](https://en.wikipedia.org/wiki/Software_system) is the environment of a software engineering task. It consists of a number of separate technologies and artifacts, which are used to set up other programs and documentation. [**Technologies**](https://en.wikipedia.org/wiki/Information_technology),  e.g.,  frameworks  and  libraries, are reusable [third party software systems](https://en.wikipedia.org/wiki/Third-party_software_component) that provide  functionality  meant  to  be  used  in  different systems possibly several times. We try to put the commonly known kinds of technologies into a taxonomy and extend this basic taxonomy in our Prelude by more concrete classifiers, such as _IDE_.

<img src="https://github.com/softlang/megalib/blob/master/docs/Technology.jpg" alt="func pic"/>

1. **Application**: An [application](https://en.wikipedia.org/wiki/Application_software) is reusable in the sense of executing it in various contexts, e.g., Microsoft Office or any compiler.
2. **Platform**: A [platform](https://en.wikipedia.org/wiki/Computing_platform) provides tool support for processing languages, e.g., the [Java platform](https://en.wikipedia.org/wiki/Java_(software_platform)).
3. **Library**: A library contains reusable code that has to be called from ones own code, e.g., [Java Swing](https://en.wikipedia.org/wiki/Swing_(Java)) as a whole.
4. **API**: An API provides an abstraction layer of another technology, e.g., [Java Swing's](https://en.wikipedia.org/wiki/Swing_(Java)) JFrame class is an interface to GUI frames.
5. **Framework**: A [framework](https://en.wikipedia.org/wiki/Software_framework) is used to generate incomplete software, where specific functionality still has to be added by the user.
6. **Plugin**: [Plugins](https://en.wikipedia.org/wiki/Plug-in_(computing)) may extend the functionality of an existing technology such that they are added as an integral part at a later point.
7. **Service**: A service provides very specific reusable functionality in conforming to the [SOA](https://en.wikipedia.org/wiki/Service-oriented_architecture). It can be used by multiple clients. An example here can be found in [Scopevisio](https://www.scopevisio.com)'s architecture.

Other classifiers that may be considered in the future are _interactive_ vs _batch_, _Desktop_ vs _Mobile_ vs _Web_ and _distributed_ vs _non-distributed_.
### implements

A system can implement a function. Thus it realizes the defined mapping from domain languages to range languages.

        implements < System # Function

A system may further implement a language such that it provides capabilities to process any digital entities that are element of the language.

        implements < System # Language

### reuses

In the utopia any kind of software you write is actually reused. An application you write would already reuse technology or other systems. Further, technologies may already reuse existing solutions in the form of other technologies. For example, Xtext reuses ANTLR underneath, but hides its complexities.

        reuses < System # System

### uses

A system can follow the abstract instructions of software concepts in terms of usage. It may use a _design_ or _architectural pattern_ in its own realization. 

        uses < System # DesignPattern
        uses < System # ArchitecturalPattern

Further, it could realize common _processes_ itself, such as parsing or serialization.

        uses < System # AbstractProcess

At last, it may realize certain conceptual constellations of artifacts that we call _Constructs_. The meaning of _Constructs_ goes beyond that of a _design pattern_. It does not only have implications on the structural relationship, but also on the functionality that is provided when following conceptual constructs.

        uses < System # Construct

### facilitates

Technologies sometimes do not realize concepts, but provide support such that you can use a software concept in your own system. Here, we speak of a 'deferred usage' or _facilitation_. Thus, if the technology is correctly used by a system, then the concepts that are facilitated are used by the system.

        facilitates < Technology # DesignPattern
        facilitates < Technology # ArchitecturalPattern
        facilitates < Technology # AbstractProcess
        facilitates < Technology # Construct

### supports

As described in [Concept Classification](Concept-Classification) we can identify problem spaces and solution spaces when looking at calls for papers or certain community web resources. A technology can concretely provide _supporting_ functionality for such a problem space.
 
        supports < System # ProgrammingDomain 

Complementarily, it a technology can belong to a solution space.

        belongsTo < Technology # TechnologySpace

### bridgesTo

To explain the relationship _bridgesTo_ we have to take a look again at [_correspondsTo_](Core-Vocabulary#correspondsto). There, we stated that two artifacts that hold the same data may be structurally similar but are elements of two different languages. This typically happens when do _space traveling_. Typically a technology may create a bridge from one technological space to another. For example, in JAXB you actually want to travel from your technological space _JavaWare_ to the space _XMLWare_ to profit from some benefits in that space. With JAXB, you can map JVM objects to XML objects. Thus, JAXB _bridgesTo_ XMLWare_ and itself belongs to _JavaWare_.

        bridgesTo < Technology # TechnologySpace

### managedBy

Any technology's implementation may be managed in some repository. Right now, a repository is a role for an addressable artifact that is deployed locally or on the web.

        managedBy < System # Artifact

### Deployment

Any technology is deployed as a set of artifacts as soon as it is used. For example, Java libraries are typically deployed as some .jar Files at the local file system. The previous sentence already holds two pieces of information. Technologies are _deployed as_ artifacts. Such artifacts are _deployed at_ some local file system. The local computer is a node that is addressable through an IP or MAC address.

        deployedAs < Technology # Artifact
        Node < Entity
        deployedAt < Artifact # Node