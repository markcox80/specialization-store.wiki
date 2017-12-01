The specialization store system provides a new kind of function,
called a store function, whose behavior is determined by the *types*
of objects given as arguments to the store function.

Associated with each store function is a set of *specialization*
objects. Each specialization encapsulates behavior and the domain for
which the behavior is defined.

A premise of specialization store is that all specializations should
perform the same task. Specializations should only differ in how the
task is performed. This premise resolves ambiguities that arise when
using types, rather than classes, to select the most specific
specialization to apply.

Specialization store is a major component of a related system,
the
[template-function system](https://github.com/markcox80/template-function/). A
wiki page in that project
outlines
[one of the problems](https://github.com/markcox80/template-function/wiki/Motivating-the-Template-Function-System) the
specialization store system was designed to address.

The following list summarizes the major differences between a store
function and common lisp's
[generic function](http://www.lispworks.com/documentation/HyperSpec/Body/07_f.htm):
- Types rather than classes are used to select behavior.
- Optional, rest and/or keyword arguments are considered when
  determining behavior.
- Initialization forms for optional and keyword arguments are part of
  the state of a store function.
- Support for compile time optimizations.
- No support for method/specialization combination.
- No support for argument precedence.
- No support for class precedence.

# Tutorials
1. [An Introduction](https://github.com/markcox80/specialization-store/wiki/Tutorial-1:-An-Introduction)
2. [Optional, Keyword and Rest Arguments](https://github.com/markcox80/specialization-store/wiki/Tutorial-2:-Optional,-Keyword-and-Rest-Arguments)
3. [Compile Time Support](https://github.com/markcox80/specialization-store/wiki/Tutorial-3:-Compile-Time-Support)