1) Goto your tests folder (that you should have created on installing WAT)
2) Create a script that extends from WATTest
3) Name this script "test_<NAMEHERE>"
4) Create a method called "test_<NAMEHERE>" that takes no parameters inside that script
5) Inside that method, call into the inherieted expect property to test. 

e.g

```
extends WATTest

test_twenty_is_equal_to_ten_plus_ten():
    expect.is_equal(20, 10 + 10, "10 is equal to 10")

test_ten_is_equal_to_twenty_subtract_ten():
    expect.is_equal(10, 10 - 10, "10 is equal to 20 - 10")
```

Then you can run your tests by clicking on WAT:TestRunner -> Run All Tests