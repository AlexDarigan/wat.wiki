# UI & Settings

## UI

__Run All Tests__ : Will run all tests inside the res://tests/ folder and any sub-folders (note subfolders can only be one level deep so far)

__Run Script -> & Select Script__ : These two allow you to run a single script if you don't want or need to run all tests.

__Clear__ : Clears the WAT Results and Output display.

__Print Stray Nodes__ : This was a debug method I created to solve some memory leaks but I've decided to keep it in because it was incredibly useful after running. (Note: The Godot Editor itself has five stray nodes that represents the main scene windows, feel free to disregard them).

__Default Settings__ : Resets everything to the base default setting.

## SETTINGS

### ENFORCE TYPING

Enforce Typing is a set of settings intended on how to handle optional typing when [doubling](https://github.com/CodeDarigan/WAT/wiki/Doubles) scripts. 

__Parameters__: 
  - When ticked, any parameters in a doubled script with a type keep their types in their copy. 
  - When not ticked, all doubled parameters lose their typing in the copy.

__Return Value__:
  - When ticked, any methods in a doubled script will keep their return value type (if defined in source)
  - When not ticked, all return value typing is removed in a double script

__Ignore Void__:
  Note: This is only relevant is Return Value is ticked
  - When ticked: Any method uses "void" as its return type will be removed (but other return values are kept)
  - When not ticked: Any method that uses "void" as its return type will be removed (but other return values are kept)

### SET PREFIXES

WAT uses prefixes defined here to know which tests to run. This is especially good if you want to run different suites of tests. The first box defines script prefixes, the second box defines method prefixes. 

Note: WAT will read anything here as "prefix + _" so if you want to run a test method with a test prefix, write the method as "test_whatever_the_method_is_called". Same for scripts. You do not need to add the underscore in the prefix setting text boxes yourself.