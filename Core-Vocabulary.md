This page introduces the core types and relations. Every thing that we want to talk about is a conceptual instance of the type _Entity_. 

## Language
_Languages_ are sets composed of digital entities. The sets are defined by their concrete syntax, abstract syntax, well-formedness constraints and their semantics. For their detailled classification, refer to the page on 'Language Classification'.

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
2.) An artifact can be part of a system. So, whenever you write an application any source file is part of the whole.
3.) An artifact can be part of a technology. The necessity for expressing this parthood is not obvious. It is basically a shortcut for saying that the artifact is a part of the deployed version of the technology. Remember that an entity of type _Technology_ is conceptual and not digital!
4.) Many times, you do not want to speak about a whole technology, but about its components. An explanation that refers to existing components is more clear than always relating to the technology as a whole, whenever components can be identified.
5.) The same goes for systems. Any conceptual whole that is deployed as a set of artifacts can be explained by referring to its separate parts.

### conformsTo

### correspondsTo

### represents

## Function

### Function Application

## Technology

### implements

### uses

### reuses

### facilitates

### supports

### belongsTo

### bridgesTo

### managedBy

### deployedAs

### partOf

## System

### uses

### reuses

### partOf