# Yielding

Sometimes when you are running your tests, you may need to wait for a signal to be called before an expectation is met. You could use yield on the object directly you're waiting to emit the signal but it might never come which will leave your test hanging forever. 

With this in mind, WAT introduces two yield methods:

## until_signal(emitter: Object, event: String, time_limit: float)

This will wait until a signal is emitted unless the time_limit runs out. To use this in your test scripts, invoke it as:

yield(until_signal(emitter, signal, time_limit), YIELD)

This returns a custom timer object. If the signal is emitted OR the timer times out, it emits the signal "finished" aliased in the test script as the const YIELD.

Bonus: until_signal will automatically call [watch](#https://github.com/CodeDarigan/WAT/wiki/Signal-Watchers) for you as well.

## until_timeout(time_limit: float)

Sometimes you may just want to wait in general but not for any specific signal. In this case, you can use until timeout by invoking it as:

yield(until_timeout(time: float), YIELD)