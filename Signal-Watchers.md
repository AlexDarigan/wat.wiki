WAT Test comes with the watch method that lets you track signals along with their emitters and arguments. To invoke it, call `watch(emitter, _signal: String) -> void:` inside your test script

e.g

```
extends WATTest

func test_track_signals():
    var emitter = bomb.new()
    add_child(emitter)
    watch(emitter, "_exploded")
```

When this is implemented, you can use the signal based expectation methods.

You may also require the use of the [Simulate](https://github.com/CodeDarigan/WAT/wiki/Signal-Watchers) method if your signals are not immediate.