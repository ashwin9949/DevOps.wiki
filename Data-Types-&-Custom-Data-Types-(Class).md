https://replit.com/@enaard/Python-3?v=1#main.py


#data types Fundamental data types - value in python
## int -Integer, all numbers

int([x]) -> integer int(x, base=10) -> integer

Convert a number or string to an integer, or return 0 if no arguments are given.  If x is a number, return x.int().  For floating point numbers, this truncates towards zero.

If x is not a number or if base is given, then x must be a string, bytes, or bytearray instance representing an integer literal in the given base.  The literal can be preceded by '+' or '-' and be surrounded by whitespace.  The base defaults to 10.  Valid bases are 0 and 2-36. Base 0
## float 
Convert a string or number to a floating point number, if possible

## bool
bool(o: object=...)

bool(x) -> bool

Returns True when the argument x is true, False otherwise. The builtins True and False are the only two instances of the class bool. The class bool is a subclass of the class int, and cannot be subclassed

## str -string, all chars
str(o: object=...) str(o: bytes, encoding: str=..., errors: str=...)

str(object='') -> str str(bytes_or_buffer[, encoding[, errors]]) -> str

Create a new string object from the given object. If encoding or errors is specified, then the object must expose a data buffer that will be decoded using the given encoding and error handler. Otherwise, returns the result of object.str() (if defined) or repr(object). encoding defaults to sys.getdefaultencoding(). errors defaults to 'strict'.

## list
list() list(iterable: Iterable[_T])

Built-in **mutable** sequence.
(immutable - unchanging over time or unable to be changed. "an immutable fact")

If no argument is given, the constructor creates a new empty list. The argument must be an iterable if specified.
## tuple
tuple(iterable: Iterable[_T_co]=...)

Built-in **immutable** sequence.

If no argument is given, the constructor returns an empty tuple. If iterable is specified the tuple is initialized from iterable's items.

If the argument is a tuple, the return value is the same object.
## set
set(iterable: Iterable[_T]=...)

set() -> new empty set object set(iterable) -> new set object

**Build an unordered collection of unique elements.**
## dict
dict(**kwargs: _VT) dict(map: Mapping[_KT, _VT], **kwargs: _VT) dict(iterable: Iterable[Tuple[_KT, _VT]], **kwargs: _VT)

dict() -> new empty dictionary dict(mapping) -> new dictionary initialized from a mapping object's     (key, value) pairs dict(iterable) -> new dictionary initialized as if via:     d = {}     for k, v in iterable:         d[k] = v dict(**kwargs) -> new dictionary initialized with the name=value pairs     in the keyword argument list.  For example:  dict(one=1, two=2)

#Class --> Custom data type
A class definition defines a class object (see section The standard type hierarchy):

   classdef    ::= [decorators] "class" classname [inheritance] ":" suite    inheritance ::= "(" [argument_list] ")"    classname   ::= identifier

A class definition is an executable statement.  The inheritance list usually gives a list of base classes (see Metaclasses for more advanced uses), so each item in the list should evaluate to a class object which allows subclassing.  Classes without an inheritance list inherit, by default, from the base class "object"; hence,

   class Foo:        pass

is equivalent to

   class Foo(object):        pass

The class’s suite is then executed in a new execution frame (see Naming and binding), using a newly created local namespace and the original global namespace. (Usually, the suite contains mostly function definitions.)  When the class’s suite finishes execution, its execution frame is discarded but its local namespace is saved. [3] A class object is then created using the inheritance list for the base classes and the saved local namespace for the attribute dictionary. The class name is bound to this class object in the original local namespace.

The order in which attributes are defined in the class body is preserved in the new class’s "dict".  Note that this is reliable only right after the class is created and only for classes that were defined using the definition syntax.

Class creation can be customized heavily using metaclasses.

Classes can also be decorated: just like when decorating functions,

   @f1(arg)    @f2    class Foo: pass

is roughly equivalent to

   class Foo: pass    Foo = f1(arg)(f2(Foo))

The evaluation rules for the decorator expressions are the same as for function decorators.  The result is then bound to the class name.

Programmer’s note: **Variables defined in the class definition are class attributes**; they are shared by instances.  Instance attributes can be set in a method with "self.name = value".  Both class and instance attributes are accessible through the notation “"self.name"”, and an instance attribute hides a class attribute with the same name when accessed in this way.  Class attributes can be used as defaults for instance attributes, but using mutable values there can lead to unexpected results.  Descriptors can be used to create instance variables with different implementation details.

See also:

  PEP 3115 - Metaclasses in Python 3000      The proposal that changed the declaration of metaclasses to the      current syntax, and the semantics for how classes with      metaclasses are constructed.

  PEP 3129 - Class Decorators      The proposal that added class decorators.  Function and method      decorators were introduced in PEP 318.

#Specalized data types -> data types/extension data types
#None