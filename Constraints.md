The following constraints are validated in the checker.

### Creation Time Constraints

The following critical constraints are checked as the internal model is filled by the checker. They all focus on ordering constraints such that anything has to be declared before it is used.

* The right side of a subtyping declaration is a declared type or Entity.
* Multiple inheritance is not enabled.

* The left side of an instantiation is neither a declared type nor Entity.
* The right side of an instantiation is a declared type.
* We do not allow entities to instantiate multiple types.

* A relation declaration refers to types that are already declared.
* A relation declaration does not appear more than once.

* A relation instance does not appear more than once.
* A relation instance has to fit to exactly one declaration.
* The left and right side of a relation instance have to be declared instances.

* A function has only one declaration. Overloading is not enabled.
* The domains and ranges of a function are declared language instances.

* A function application exists only once.
* A function application fits to a declaration such that the input instances are declared elements of the (subset of) domains and the output instances are declared element of the (subset of) ranges.

### Well-Formedness Constraints

The following constraints are checked after the model has been created. These checks validate necessary completeness and try to identify unwanted cycles.

* There is no direct instance of Technology. Only subtypes are instantiated for clarity.
* There is no direct instance of Language. Only subtypes are instantiated for clarity.
* Every instance is linked to a resource, if its name does not start with '?'.
* Every technology uses at least one language.
* Every function is implemented.
* Every function is applied at least once.
* Every artifact is element of a language.
* Every artifact has a role.
* Every artifact has a manifestation.
* Every language is defined or implemented.

* There is no cycle in subset/parthood/conformance/subtyping relationships.
* Every link is a well formed URL.
* Every link has to refer to an available web resource.