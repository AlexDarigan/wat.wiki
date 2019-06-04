# Doubles

When testing your more complicated scripts and/or scenes that require other scripts, you will need to make use of Test Doubles, either because you don't have those dependencies implemented yet or because you want to localize your potential problem zone to the current script your test.

You can double loaded scripts by calling: `var double = double_script(arg)` 

where the argument can be, A string path to a script (eg. "res://example.gd"), a loaded script (eg. const example = preload("res://example.gd") or a classname (eg. Example)

You can double loaded scenes by calling: `var double = double_scene(arg)`

Where the argument can be a string path to the scene (eg "res://example.tscn") or a loaded PackedScene (eg. const example = preload("res://example.tscn")

var double holds a manager for the double instance and is not the instance itself. When you need to pass in the dependency, pass in the instance attribute e.g "class_to_be_tested.new(double.instance)

In either the post or end methods of a test script, you must call free on the double instance (ie double.instance.free()) to clear it from memory if no other script will be freeing it. 

### Note:
At this moment you cannot double inner classes (if you do have an inner class in a script you are doubling, all of their properties will be merged into the base script, avoid doing this because it could easily cause a name conflict)


## Dummy

When you double a script, it will create default implementations of all the methods in any of the user-defined (ie non built-in) sources of it. It won't add this implementation to built-in methods *unless* they were already overriden in the user-defined scripts. This methods all return false by default. If you want to change their behavior to return certain behavior, you can use the stub method of double.

## Stubs

In some cases, you may want a dummy method to return a certain value depending on argument values. For example, you want to avoid censored words in your register methods.

```func register(username: String, password: String)```

If you want this to fail if someone passes a swear, you can call double.stub with the string method name, the argument dictionary and the return value

```var double = double("res://login.gd")
double.stub("register", {"username": "feck"}, false)
```

Now if feck is passed to the register instance, it will receive the return value false.

If you want to give your methods a default return value regardless of any undefined set of arguments, you can call default with the method name and default return value. 

```double.default("register", true")```

In this case, the doubled register method will return true (if it doesn't find any matching stubs). With doubles in mind, you can now use the was_called, was_not_called, was_called with arguments expectation methods.

### Note

When doubling a scene, you need to add a string nodepath to the node that has the method you want to stub. For example, if the tree is root -> A, you would write:

`double.stub("A", "register", {"username": "feck"})`

This is the same for most scene doubles as well. Use "." if you want to access the root.

## Execute

Doubles also have an additional execute method that lets you invoke methods manually, it requires the string method name, the int arg count, then the arguments as a separated list.

`e.g "double.execute("register", 2, "alex", "supersecretpassword")`

Next: [Signal Watchers](https://github.com/CodeDarigan/WAT/wiki/Signal-Watchers)