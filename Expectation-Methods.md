# Expectation Methods

When writing tests, you make use of an "expect" script that contains a number of helper methods to simplify your testing needs. All of these methods make use of an "expectation" string value as their last argument that is the message we see
on the left side of the results tree.

[is_true](#istrue) |
[is_false](#isfalse) |

<a name ="istrue"></a>
```
is_true(value: bool, expect: String) -> void:

Takes a boolean value and succeeds if it is true
```

<a name="isfalse"></a>
```
is_false(value: bool, expectation: String) -> void:

The inverse of [is_true](#istrue)
```
[is_equal](#isequal) |
[is_not_equal](#isnotequal) |
[is_greater_than](#isgreaterthan) |
[is_less_than](#islessthan) |
[is_equal_or_greater_than](#isequalorgreater) |
[is_equal or less than](#isequalorless) |
[is_in_range](#isinrange) |
[is_not_in_range](#isnotinrange) |
[has](#has) |
[does_not_have](#doesnothave) |
[is_type](#istype) |
[is not_type](#isnottype) |
[is_null](#isnull) |
[is_not_null](#isnotnull) |
[was_called](#wascalled) |
[was_not_called](#wasnotcalled) |
[was_called_with_arguments](#wascalledwitharguments) |
[signal_was_emitted](#signalwasemitted) |
[signal_was_not_emitted](#signalwasnotemitted) |
[string_contains](#stringcontains) |
[string_does_not_contain](#stringdoesnotcontain) |
[string_begins_with](#stringbeginswith) |
[string_does_not_begin_with](#stringdoesnotbeginwith) |
[string_ends_with](#stringendswith) |
[string_does_not_end_with](#stringdoesnotendwith) |

### is false<a name="isfalse"></a>
