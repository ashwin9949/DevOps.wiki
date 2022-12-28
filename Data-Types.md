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
