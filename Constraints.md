The following constraints are validated by the checker.

### Creation Time Constraints

The following critical constraints are checked during the parsing process by the checker. The ANTLR based parser basically processes each line from start to end. Therefore, anything has to be declared before it is used. Whenever a critical constraint is violated, the parsing process stops and returns error messages. 

* The right side of a subtyping declaration is a declared type or 'Entity'.
* Multiple inheritance is not allowed.
* Any type only exists once.
* Any entity only exists once.
* Any relationship between two or more instances only exists once.
* The right side of an instantiation is a declared type.
* The left side of an instantiation is neither a declared type nor 'Entity'.
* An entity cannot be instance of multiple types.
* Every relation declaration refers to types that are already declared.
* A relation instance has to fit to exactly one declaration.
* The left and right side of a relation instance have to be declared instances.
* The domains and ranges of a function are declared instances of _Language_.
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