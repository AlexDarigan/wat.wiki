# Creating Test Scripts
1) Create a new script
2) Extend this script from WATTest
3) Name the script test_<YOURNAMEHERE>
4) Save the script in your tests folder*

# Adding Test Methods to Test Scripts
1) Create a method named test_<YOURNAMEHERE>
2) Inside this method, use the built-in expect property to run tests

e.g In this case we're using a Calculator script elsewhere and making sure our return values from its simple functions are as predicted.

![test](https://github.com/CodeDarigan/WAT/blob/master/screenshots/calctest.png)

The is_equal method takes three arguments, the value we're getting from our code, the value we are expecting from our scripts and a message to our future self about what we are expecting. 

3) Save the script
4) Go to WAT Test Runner -> Run All Tests

We get the following results:

![results](https://github.com/CodeDarigan/WAT/blob/master/screenshots/calcresults.png)

*This should have been created in your project root manually when you installed WAT.
