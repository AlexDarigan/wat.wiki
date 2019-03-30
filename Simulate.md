Credit to bitwes of [GUT](https://github.com/bitwes/Gut) for this piece of code.

In some cases, you may need to speed up the time in your scripts (if you're waiting for a yield* or a certain signal to be processed). In this case, you can use the simulate method from your test script: `simulate(obj, times, delta)`

This will take an obj and will run process & _physics_process on it (and its children) as fast as delta * times. 

```
extends WATTest

func test_speed():
    var forcefield = battleroyaleforcefield.new()
    add_child(forcefield)
    simulate(forecedfield, 1, 5)
```

This will process with a delta of 5 once. 

*In some cases a yield may never come, this feature is yet to be implemented to cancel them after a certain point.