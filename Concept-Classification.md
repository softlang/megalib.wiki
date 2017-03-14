In our technology models we want to relate to existing concepts denoted by common terminology. 

<img src="https://github.com/softlang/megalib/blob/master/docs/ConceptRelations.jpg" alt="func pic"/>

## Concept types

The following kinds of software concepts were identified up until now.

* A **Programming Domain** is a *'problem space'* corresponding to a field of study that defines common requirements, problems, terminology and ways for technologies or languages to support it (e.g., ModelDrivenEngineering or Metaprogramming).
* A **Technology Space** is a *'solution space'* corresponding to a field of study that is strongly related to a single instance of the following types: Technology, Language, Role, Construct, AbstractProcess and Paradigm. It contains software languages, programming tools such as IDEs, technologies, knowledge corpora, conferences and communities.
* A **Design Pattern** is a reusable technology independent solution that formalizes a *structural best practice* solution for a certain motivated problem such as the expression problem. While a design pattern formalizes best practice solutions at the *code level*, an *Architectural Pattern* provides a reusable conceptual solution at a *larger scale* (typically the component level).
* In our megamodels, we also want to relate to a field's or domain's *terminology*. In some informal documentation artifacts may be given a specific name that resembles its role in the system. We try to capture such terms as instances of **Role**. Examples are MDE-Models, MDE-Metamodels and Grammars.
* While roles refer to terminology for single artifacts, we relate to **Constructs** as terminology for certain artifact constellations that imply a given functionality or context, such as Dataframes, Semaphores or Clusters.
* An **Abstract Process** is a commonly known technology- and language-independent process that can be conceptually described. For example, parsing relates to the process of analyzing concrete syntax and creating some abstract syntax as an intermediate representation.
* All programming languages are typically classified by a **Paradigm**. A paradigm is a certain way of thinking that has implications on language semantics, available language constructs and usage benefits. For example, Object-oriented programming implies the existence of objects as roles and object graphs as constructs that have to be involved in the language semantics. It is supposed to be an intuitive way of thinking such that every thing can be formalized as an object.


## Relations between Concepts

* _Design Pattern_ and _Architectural Pattern_ provide structural relationships between structural conceptual parts or so called 'participants'. Such parts are essentially given a certain terminology that are essentially _Roles_. Thus, we can say that a role may be _participantOf_ a design or architectural pattern.
* aspectOf
* refines
* subspaceOf
* subdomainOf