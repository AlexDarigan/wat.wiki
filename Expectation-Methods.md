When writing tests, you make use of an "expect" script that contains a number of helper methods to simplify your testing needs. All of these methods make use of an "expectation" string value as their last argument that is the message we see
on the left side of the results tree.

[is true](#istrue) |
[is false](#isfalse) |
[is equal](#isequal) |
[is not equal](#isnotequal) |
[is greater than](#isgreaterthan) |
[is less than](#islessthan) |
[is equal or greater than](#isequalorgreaterthan) |
[is equal or less than](#isequalorlessthan) |
[is in range](#isinrange) |
[is not in range](#isnotinrange) |
[has](#has) |
[does not have](#doesnothave) |
[is class instance](#isclassinstance) |
[is not class instance](#isnotclassinstance) |
[is built in type](#isbuiltin) |
[is not built in type](#isnotbuiltin) |
[is null](#isnull) |
[is not null](#isnotnull) |
[was called](#wascalled) |
[was not called](#wasnotcalled) |
[was called with arguments](#wascalledwithargs) |
[signal was emitted](#signalwasemitted) |
[signal was not emitted](#signalwasnotemitted) |
[string contains](#stringcontains) |
[string does not contain](#stringdoesnotcontain) |

# Expectation Methods

<a name ="istrue"></a>
```
is_true(value: bool, expected: String) -> void:

Takes a boolean value and succeeds if it is true
```
<br></br>
<a name="isfalse"></a>
```
is_false(value: bool, expected: String) -> void:

The inverse of is_true
```
<br></br>
<a name="isequal"></a>
```
is_equal(a, b, expected: String) -> void:

Compares two values of any type and succeeds if they are equal
```
<br></br>
<a name="isnotequal"></a>
```
is_not_equal(a, b, expected: String) -> void:

The inverse of is_equal
```
<br></br>
<a name="isgreaterthan"></a>
```
is_greater_than(greater, lesser, expected: String) -> void:

Takes two values of any type and succeeds if the first value is greater
```
<br></br>
<a name="islessthan"></a>
```
is_less_than(lesser, greater, expected: String) -> void:

The inverse of is_greater than
(note: The lesser value is the first argument)
```
<br></br>
<a name="isequalorgreaterthan"></a>
```
is_equal_or_greater_than(greater_or_equal, lesser_or_equal, expected: String) -> void:

Takes two value of any type and succeeds if the first is equal to or greater
than the second.
```
<br></br>
<a name="isequalorlessthan"></a>
```
is_equal_or_less_than(lesser_or_equal, greater_or_equal, expected: String) -> void:

The inverse of is_equal_or_greater_than
(note: The_lesser_or_equal value is the first arguments)
```
<br></br>
<a name="isinrange"></a>
```
is_in_range(value, low, high, expected: String) -> void:

Succeeds if value (which should be numeric) is > (is greater than) low
and value (is less than) < high
```
<br></br>
<a name="isnotinrange"></a>
```
is_not_in_range(value, low, high, expected: String) -> void:

The inverse of is_in_range (not inclusive of the low/high values)
```
<br></br>
<a name="has"></a>
```
has(value, container, expected: String) -> void:

Succeeds if a container (Array, Dictionary etc) has value.
(Note: Does not work with objects)
```
<br></br>
<a name="doesnothave"></a>
```
does_not_have(value, container, expected: String) -> void:

The inverse of has
```
<br></br>
<a name="isclassinstance"></a>
```
is_class_instance(instance, type: Script, expected: String) -> void:

Succeeds if instance of object is of class type
(Use "is_built_in_type" for builtin types like ints, floats etc)
```
<br></br>
<a name="isnotclassinstance"></a>
```
is_not_class_instance(instance, type: Script, expected: String) -> void:

The inverse of is_class_instance
```
<br></br>
<a name="isbuiltin"></a>
```
is_built_in_type(value, type: int, expected: String) -> void:

This compares the value against the built in type id (which can 
be found in Godot's global TYPE_ enum)

For example, 10.0 == TYPE_REAL (real being a float)
```
<br></br>
<a name="isnotbuiltin"></a>
```
is_not_built_in_type(value, type: int, expected: String) -> void:

The inverse of is built in type
```
<br></br>
<a name="isnull"></a>
```
is_null(value, expected: String) -> void:

Succeeds if value is null
```
<br></br>
<a name="isnotnull"></a>
```
is_not_null(value, expected: String) -> void:

The inverse of is_null
```
<br></br>
<a name="wascalled"></a>
```
was_called(double, a: String = "", b: String = "", c: String = "") -> void:

Requires: DOUBLE

Takes in a double with up to three values. 

If the double is a scene, values are:

a = nodepath: String, b = method: String, c = expected: String

else if the double is a script, values are:

a = method: String, b = expected: String

Succeeds if the method was called on the double one or more times
```
<br></br>
<a name="wasnotcalled"></a>
```
was_not_called(double, a: String = "", b: String = "", c: String = "") -> void:

Requires: DOUBLE
The inverse of was_called
```
<br></br>
<a name="wascalledwithargs"></a>
```
was_called_with_arguments(double, method: String, arguments: Dictionary, expected: String) -> void:

Requires: DOUBLE
Note: This only works with Script not Scene doubles as of now

The arguments is a "arg_name: value_value" pair (e.g "{expected: "this is the value"})

Succeeds if the method was called with all of the args in the argument dictionary matching the calls values
```
<br></br>
<a name="signalwasemitted"></a>
```
signal_was_emitted(_signal: String, expected: String) -> void:

Requires: WATCH

Succeeds if the signal was emitted at least once
```
<br></br>
<a name="signalwasnotemitted"></a>
```
signal_was_not_emitted(_signal: String, expected: String) -> void:

Requires: WATCH

The inverse of signal_was_emitted
```
<br></br>
<a name="stringcontains"></a>
```
string_contains(value, string: String, expected: String) -> void:

Succeeds if string contains value
```
<br></br>
<a name="stringdoesnotcontain">
```
string_does_not_contain(value, string: String, expected: String) -> void:

The inverse of string_contains
```
