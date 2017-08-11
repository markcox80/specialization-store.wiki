Welcome to the specialization-store wiki!

The specialisation store system defines a new type of function, called a store function, whose behavior is a selected according to the _types_ of the objects given as arguments to the store function.

The major differences between a store function and common lisp's
generic function are:
- Types rather than classes are used to select behavior.
- Optional, rest and/or keyword arguments are considered when determining behavior.
- Initialization forms for optional and keyword arguments are part of the store function's state.
- Support for compile time optimizations.
- No support for method/specialization combination.