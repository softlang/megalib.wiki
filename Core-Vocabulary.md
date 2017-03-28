This page introduces the core types and relations. Every thing that we want to talk about is a conceptual instance of the type _Entity_. 

## Language
_Languages_ are sets composed of digital entities. The sets are defined by their concrete syntax, abstract syntax, well-formedness constraints and their semantics. Thus, we are only interested on those sets, where some defining artifact exists or where we know that a technology implements a function that has the capability of accepting and processing all digital entities in the language. We are not interested in talking about theoretical supersets holding elements of two languages.  

For a detailled classification, refer to the [Language Classification](Language-Classification).

## Concept

In _MegaL_ we are not only interested in digital entities. We focus on relating software concepts to physical addressable entities. Thus, we identified the following kinds of software concepts: _ProgrammingDomain_, _TechnologySpace_, _DesignPattern_, _ArchitecturalPattern_, _Role_, _Construct_, _AbstractProcess_, _Paradigm_.

The detailled classification is presented at [Concept Classification](Concept-Classification).

## Artifact
An _Artifact_ is a digital entity classified by the following main properties. Every artifact is an element of exactly one language. An _Artifact_ can have a certain _role_ in a setting. 

      elementOf < Artifact # Language
      manifestsAs < Artifact # Manifestation
      hasRole < Artifact # Role

### elementOf

Every artifact is a member of a language. Membership can be verified by using either an implemented or formal acceptor for the language.

### manifestsAs

Every artifact has a manifestation. The kind of manifestation is one of the following:

      Folder : Manifestation
      File+ : Manifestation
      File : Manifestation
      Fragment : Manifestation

      Transient : Manifestation

Most of them are self-explanatory. A folder is a known kind of file that might contain one to many files. Sometimes, it is necessary to talk about a set of files - see _File+_- such that not every file has to be modeled separately. This set of files may be additionaly located together with other files in the same folder making a link more complicated. A single file is composed of possibly multiple snippets or _fragments_. A special kind of manifestation is _Transient_. A transient manifestation implies that this digital entity exists temporarily in certain states of a use case.

### hasRole

Any digital entity may be related to using a certain terminology in the documentation. For example, ANTLR takes a _Grammar_ written in ANTLR's .g4 format. The number of roles is still growing as the conceptual set of possible terminology is hard to grasp.

### partOf

Parthood is an important relationship that is also addressed in various ways in other modeling languages, such as the UML. In our sense, the following kinds of parthood are of interest:

      1.) partOf < Artifact # Artifact
      2.) partOf < Artifact # System
      3.) partOf < Artifact # Technology
      4.) partOf < Technology # Technology
      5.) partOf < System # System

1.) An artifact can be part of another artifact. For example, an artifact that _manifests as_ a _fragment_ can be part of an artifact that _manifests as_ a _file_.
2.) An artifact can be part of a [system](Core-Vocabulary#system). So, whenever you write an application any source file is part of the whole.
3.) An artifact can be part of a [technology](Core-Vocabulary#technology). The necessity for expressing this parthood is not obvious. It is basically a shortcut for saying that the artifact is a part of the deployed version of the technology. Remember that an entity of type _Technology_ is conceptual and not digital!
4.) Many times, you do not want to speak about a whole technology, but about its components. An explanation that refers to existing components is more clear than always relating to the technology as a whole, whenever components can be identified.
5.) The same goes for systems. Any conceptual whole that is deployed as a set of artifacts can be explained by referring to its separate parts.

### conformsTo

An artifact may offer a formal description of a language’s syntax and semantics. We introduce conformsTo to cover conformance of an artifact with a syntax definition (a ‘schema’) where syntax should be understood here in a broad sense. For instance, we also view types, as defined by type systems, as languages.

        conformsTo < Artifact # Artifact

### represents

Two artifacts of typically different languages represent the same data. Thus, the same data is just noted in an alternative and possibly structurally completely different way. For example, an object and a database entry may model the same entities, but if there is no detectable mapping schema for transformation one representation into the other, we can only speak of alternative representation.

        represents < Artifact # Artifact

### correspondsTo

Correspondence basically refines alternative representation. When stating that one artifact corresponds to the other, then the same data is noted in two different ways that are structurally similar to each other. They are only similar, since an impedance mismatch may exist. Still, the mapping rules can be detected. Correspondence is necessary when talking about mapping or modeling technologies, such as Hibernate and EMF.

        correspondsTo < Artifact # Artifact

## Function

A _Function_ defines a mapping from some input (domain) languages to output (range) languages. In the following example, we define ANTLR's function "generateParser" that takes a grammar written in the .g4 format and produces a parser written in Java as output. The output cannot be any kind of Java element, but only the kind that is actually implemented.
 
<img src="https://github.com/softlang/megalib/blob/master/docs/Functions.jpg" alt="func pic" width="400" height="200"/>

        ANTLRJava subsetOf Java.
        generateParser : G4 -> ANTLRJava.

### Function Application

A _Function Application_ states a mapping (|->) from input artifacts to output artifacts. The input artifacts have to be elements of the domains and the output artifacts have to be elements of the ranges.

        generateParser(megalibGrammar) |-> megalibParser.

## Technology

Technologies,  e.g.,  frameworks  and  libraries,  provide  functionality  meant  to  be  reused  in  different settings possibly several times. Technologies can be classified by the following questions: Does it provide code that can be reused in one's own code? Does it only provide programs that can be executed? Is it a part of another composed technology from the beginning? Or is it an extension to the software technology? We distinguish five main kinds of technologies.

1. **Software**: All kinds of reusable programs that can only be executed.
2. **Library**: All kinds of technologies that provide reusable code and do not have any executable parts.
3. **Framework**: All kinds of technologes that provide library functionality as well as executable parts. Most times, frameworks provide some form of source code generation.
4. **Component**: Technologies may be essential parts of other complex composite technologies.
5. **Plugin**: Technologies may extend the functionality of an existing technology such that they are added as an integral part at a later point.

### implements

A technology/system can implement a function. Thus it realizes the defined mapping from domain languages to range languages.

        implements < Technology # Function
        implements < System # Function

A technology may further implement a language such that it provides capabilities to process any digital entities that are element of the language.

        implements < Technology

### uses

A technology can follow the abstract instructions of software concepts in terms of usage. It may use a _design_ or _architectural pattern_ in its own realization. 

        uses < Technology # DesignPattern
        uses < Technology # ArchitecturalPattern

Further, it could realize common _processes_ itself, such as parsing or serialization.

        uses < Technology # AbstractProcess

At last, it may realize certain conceptual constellations of artifacts that we call _Constructs_. The meaning of _Constructs_ goes beyond that of a _design pattern_. It does not only have implications on the structural relationship, but also on the functionality that is provided when following conceptual constructs.

        uses < Technology # Construct

### facilitates

Technologies sometimes do not realize concepts, but provide support such that you can use a software concept in your own system. Here, we speak of a 'deferred usage' or _facilitation_. Thus, if the technology is correctly used by a system, then the concepts that are facilitated are used by the system.

        facilitates < Technology # DesignPattern
        facilitates < Technology # ArchitecturalPattern
        facilitates < Technology # AbstractProcess
        facilitates < Technology # Construct

### supports

As described in [Concept Classification](Concept-Classification) we can identify problem spaces and solution spaces when looking at calls for papers or certain community web resources. A technology can concretely provide _supporting_ functionality for such a problem space.
 
        supports < Technology # ProgrammingDomain 

Complementarily, it a technology can belong to a solution space.

        belongsTo < Technology # TechnologySpace

### bridgesTo

To explain the relationship _bridgesTo_ we have to take a look again at [_correspondsTo_](Core-Vocabulary#correspondsto). There, we stated that two artifacts that hold the same data may be structurally similar but are elements of two different languages. This typically happens when do _space traveling_. Typically a technology may create a bridge from one technological space to another. For example, in JAXB you actually want to travel from your technological space _JavaWare_ to the space _XMLWare_ to profit from some benefits in that space. With JAXB, you can map JVM objects to XML objects. Thus, JAXB _bridgesTo_ XMLWare_ and itself belongs to _JavaWare_.

        bridgesTo < Technology # TechnologySpace

### managedBy

Any technology's implementation may be managed in some repository. Right now, a repository is a role for an addressable artifact that is deployed locally or on the web.

        managedBy < Technology # Artifact

### Deployment

Any technology is deployed as a set of artifacts as soon as it is used. For example, Java libraries are typically deployed as some .jar Files at the local file system. The previous sentence already holds two pieces of information. Technologies are _deployed as_ artifacts. Such artifacts are _deployed at_ some local file system. The local computer is a node that is addressable through an IP or MAC address.

        deployedAs < Technology # Artifact
        Node < Entity
        deployedAt < Artifact # Node

## System

At last, we want to capture a whole use case context as a _system_. Such systems may hold professionally coordinated sets of data, in which case we call them _Application_. In other cases the sets of data may only be managed by the user, in which case we call them _UserFiles_.
        
        Application < System
        UserFiles < System

### reuses

In the optimistic scenario any kind of software you write is actually reused. An application you write would already reuse technology or other systems. Further, technologies may already reuse existing solutions in the form of other technologies. For example, Xtext reuses ANTLR underneath, but hides its low level complexities.

        reuses < System # System
        reuses < System # Technology
        reuses < Technology # Technology

### uses

Not only technical solutions are used again. Conceptual solutions are used by systems as well to profit from best practice, especially when relying on technologies that already facilitate such usage.

        uses < System # DesignPattern
        uses < System # ArchitecturalPattern
        uses < System # AbstractProcess
        uses < System # Construct