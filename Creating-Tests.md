## Creating Test Scripts
1) Create a new script
2) Extend this script from WATTest
3) Name the script test_YOURNAMEHERE
4) Save the script in your tests folder*

(*This should have been created in your project root manually when you installed WAT.)

# Adding Test Methods to Test Scripts
1) Create a method named test_YOURNAMEHERE
2) Inside this method, use the built-in expect property to run tests

e.g In this case we're using a Calculator script elsewhere and making sure our return values from its simple functions are as predicted.

![test](https://github.com/CodeDarigan/WAT/blob/master/screenshots/calctest.png)

The is_equal method takes three arguments, the value we're getting from our code, the value we are expecting from our scripts and a message to our future self about what we are expecting. 

3) Save the script
4) Go to WAT Test Runner -> Run All Tests

We get the following results:

![results](https://github.com/CodeDarigan/WAT/blob/master/screenshots/calcresults.png)

The root of this tree holds information about how many test scripts passed. In this case 0 of 1 test scripts passed. 

Test Scripts are all children of the root. Test Script branches tell us how many of their test methods passed. In this case
0 of 1 test methods passed.

Test Methods are all children of their respective test script parents. Test Methods tell us how many of their expectations
passed. In this case 1 of 2 expectations passed.

When an expectation passes, it turns green. In this case 5 + 5 is equal to 10 has passed. However 10 - 5 is equal to 5 did not pass. If we look to the right side of that Expect we see 

"Result | INT | 50 | != | INT | 5" 

telling us that the actual result we got (in this case 50) from calc.subtract is not the one we expected (5) indicating a bug in our code. 

Let's take a look at the subtract method of our Calculator script.

![calculatorscript](https://github.com/CodeDarigan/WAT/blob/master/screenshots/calcscript.png)

It seems instead of using - (minus operator) for our subtract method, we used the * (multiplication operator). This is valid code so it wouldn't cause a warning but it is still incorrect code. 

5) Fix the error (in this case change * to -)
6) Run the tests again

![rerunresults](https://github.com/CodeDarigan/WAT/blob/master/screenshots/calc_fixed_result.png)

Our error was corrected. We got the expected value. 

The expecations went green because they were correct. The test method went green because all of its expectations were met. The test script went green because all of its test methods were correct and finally the test root went green because all of the test scripts were correct.

## Fixtures

In our example, we had written the following code:

`var calc = calculator'

Often when testing a script, we may want to create a fresh version of it (especially if it is stateful as games tend to be). With this in mind, WAT has four additional methods that you can override:

- start(): This runs before any of the tests and can help set up something you want to test in each of your scripts but state doesn't matter (for example our calculator script):

- pre(): This runs before each method. It is useful to run to refresh objects that require state (a scorekeeper script for example)

- post(): This runs after every test. It can be used to free any extraneous objects that might be floating around in memory (though often pre() may take care of that anyway).

- end(): This runs once the script has finished testing every method. 

Next: [Expectation Methods](https://github.com/CodeDarigan/WAT/wiki/Expectation-Methods)
