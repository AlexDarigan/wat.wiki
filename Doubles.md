# Doubles

When testing your more complicated scripts and/or scenes that require other scripts, you will need to make use of Test Doubles, either because you don't have those dependencies implemented yet or because you want to localize your potential problem zone to the current script your test.

You can double loaded scripts by calling: var double = double.script(arg) 

where the argument can be, A string path to a script (eg. "res://example.gd"), a loaded script (eg. const example = preload("res://example.gd") or a classname (eg. Example)

You can double loaded scenes by calling: var double = double.scene(arg)

Where the argument can be a string path to the scene (eg "res://example.tscn") or a loaded packedscene (eg. const example = preload("res://example.tscn")

var double holds a manager for the double instance and is not the instance itself. When you need to pass in the dependecy, pass in the instance attribute e.g "class_to_be_tested.new(double.instance)

## Note:
At this moment you cannot double inner classes (if you do have an inner class in a script you are doubling, all of their properties will be merged into the base script, avoid doing this because it could easily cause a name conflict)

## Dependecies
## Dummy
## Stubs