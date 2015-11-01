# Tester

Kodr uses it's own custom test suite based on use cases encountered on the system

This document is a documentation of the python test suite

The following are function available under the **Brython_Tester** global namespace inside the challenge editor
**Brython_Tester** is imported with the name **Test**.

Some of the functions exposed are not meant to be used inside challenges but are used by the application
accordingly I will highlight the difference by using **Test** whenever a function is meant for use in the python test tab.

## API

##### Brython_Tester.**init**
 
Initialise the Test object's and brython (should it not have ran before)
imports the io module in order to use StringIO to mock inputstream

##### Brython_Tester.**run_test**

Runs the test code that used internally to evaluate challenges

##### Brython_Tester.**add_test**

Append an additional test to the report used internally by all test methods bellow

#### Brython_Teser.**on_test_error**

Brython_Teser.**on_test_error(fn)**

Internal api hook that fires when an error in the test occurs


##### Brython_Tester.**unset_input**

resets input stream back to normal input behavior (prompt user) used internally by the kodr
see set_input bellow


##### Brython_Tester.**get_report**

returns the test report object the report is of the form
    
 *    {Boolean} passed whether the entire test suite passed or not
*     {Number} score the accumulated score the user acquired from the test
*     {[Test]} passes an array of the tests that passed
*     {[Test]} failures an array of the tests that failed
*     {[Test]} tests an array of all tests
*     A single test object is of the form
     *         {Boolean} passed  whether this test passed or not
     *         {String}  message the message that is to be displayed
     *         {Number}  score   the score awarded for passing this test
     *         {String}  tag     a string labeling this test in case passing it is special

This is used internally to collect evaluate whether the user solved the challenge as well as how effective was he in doing so

##### Brython_Tester.**set_code(String)**
   
sets code to run test against, used internally when running the tests

### Test API module

The Test module is inject into the test tab of the challenge by default as if `import Test` was written

Below are the parts of the Brython_Tester object that are exposed for challenge test

##### Test.get_code

Test.**get_code()**

Returns the current solution that is being tested as string.
useful when running static analysis on the users code

```
code = Test.get_code()
if len(code) == 0:
   Test.fail("Your solution can not be empty")
```

```
code = Test.get_code()
if len(Test.util.match(code, "else|elif")) > 0:
   Test.fail("You should solve this problem without using else of elif statements")
```
##### Test.set_input

Test.**set_input([String|Array])**

Sets the input stream that will be read should input be called during run

>**ins** can be a string where input is separated by new line or array of various inputs

used when running user code when code expects input

```
Test.set_input([1,2])
Test.run_code()
```
or
```
Test.set_input("1\n2")
Test.run_code()
```

if input is not set and the code that runs contains input you will get

    ValueError: I/O operation on closed file

##### Test.run_code

Test.**run_code()**

run code the user's current solution returns the Debugger's session object an object used to get information about the run it contains the following information

```
- {String}  stdout     The final output to the console from the last state that ran
- {[State]} prints     An array that is composed of every time the print function
          - {String}   data    The line printed in from this statement
          - {String}   stdout  The overall prints up to this print statement
- {Object}  locals     A dictionary containing all the variables declared in
                       the scope of the last state that ran
- {Object}  globals    A dictionary containing all the variables declared globally
                       in the last state that ran
- {[State]} states     An array of the state of the program after each line ran
- {Boolean} error      whether an error occurred during the run
- {State}   errorState the state containing the error also contains information
                       about the error see Debugger's doc for properties
                       in case of an error this is the last state that rant
```

##### Test.ok

Test.**ok([Object] | [message:Sting][, score:Number][, tag:String])**

Adds a passing test to the report with message, score and tag

All fields are optional can take a dictionary with the values

@param (String) message  message to write on success or fail default "Test Passed"
@param (Number) score    score awarded for test
@param (String) tag      tag associated with this test

@return Boolean          always True

Example

```
   Test.ok()                 # pass use default message score is 0
   Test.ok(10)               # pass this test and award score of 10
   Test.ok(10, "awesome")    # pass this test and award score of 10 tag test with the word "awesome"
   Test.ok("You did it", 10) # pass test while overwriting the default message and setting score
```

##### Test.**fail**

Test.**fail([Object] | [message:Sting][, score:Number][, tag:String])**

Adds a failing test to the report with optional message, score and tag
works same as Test.ok
you can only assign positive score to passing tests so fail can not go past 0 however you can assign negative.

always returns False

Can be used to print more detailed fail report

```
   Test.fail()
   Test.fail("Sorry you failed a test case :)")
```

##### Test.**assert**

Test.**assert(Object | test [, message:Sting[, fail_message:Sting]][, score:Number][, tag:String])**

Adds a test to the report with optional message, score and tag
The test passes based on the boolean _test_ expression passed as the first argument

follows similar rules to Test.ok

Example

```
   Test.assert(1 < 3)
   Test.assert(1 < 3,  10)
   Test.assert(1 < 3,  "success", "fail", 10, "tag")
   Test.assert(1 < 3,  "success", 10)
   Test.assert({
       "test": 1< 3,
       "message": "success",
       "fail_message": "fail",
       "score": 10,
       "tag": "tag",
   })
```

##### Test.**expect**

Test.**expect(Object | test, expect [, message:Sting[, fail_message:Sting]][, score:Number][, tag:String])**

Adds a test to the report with optional message, score and tag
The tests passes based on whether the test argument is deeply equal to the expected argument

follows similar rules to Test.assert and Test.ok with the addition of an argument expect meant to test against expected value.
can be used to compare any value but mostly used for string comparison
the test value if string will be stripped of its last new line character (since print in python appends a newline character.

The default message of expect in case was not overwritten is "Expected {test value} to equal {expected value}

@return Boolean True if test is equal to expect

Example

```
   Test.expect(1,1)
   Test.expect(True,True, 10)
   Test.expect({
       "test": "Hello There\n",
       "expect": "Hello There"
       "message": "success",
       "fail_message": "you failed",
       "score": 10,
       "tag": "tag",
   })
```

Test.**expect_for**

Identical to Test.expect with the addition of one extra argument at the beginning

Example

```
  Test.set_input([2, 3])
  hist = Test.run_code()
  Test.expect_for("arguments first input 2 and second input 3",hist.stdout, sol(2, 3), 10)
```

##### Test.**matches**

Test.**matches(Object | test, expect [, message:Sting[, fail_message:Sting]][, score:Number][, tag:String])**

Adds a test report that tests if `test` matches `expect` a regular expression

Works similar Test.expect with the exception that the expected value is a regular expression not a string

@return Boolean True if test did match the expected regex

Example

```
  Test.matches(Test.get_code(), "[\s\s]else[\s\S]", "Test Passed", "Code should contain else statement", 10)
  # or
  Test.matches({
        "test":Test.get_code(),
        "expect":"[\s\s]else[\s\S]",
        "fail_message":"Code should contain else statement",
        "score":10
  )
```

##### Test.**exists**

Test.**exists(Object | object, key [, message:Sting[, fail_message:Sting]][, score:Number][, tag:String])**

@return Boolean True if the key is defined in the object

Adds a test report that tests if an `object` has `key` defined
Used often with the locals and globals dict to check if a variable was defined

Example

say the challenge has the following solution code

```
weight = input()
height = input()
print("Your BMI is", weight/(height*height))
```

```
hist = Test.run_code()
Test.exists(hist.locals, 'weight', "weight exists","You Should have defined a weight variable", 20)
```

#### Additional helper methods

These methods mirror the behavior of the above methods with the expectation that they do not append a test object to the report making it possible to test for multiple cases without affecting the report, or testing bonus test cases that are not required by the challenge.

##### Test.util.**matches**

Test.util.**matches(expect, test, flags)**

test a regular expression except against a string test 

@param  {String} expect a regex string

@param  {String} test   string to test

@param  {String} flags  flags for regex

@return {Boolean}       whether the regex matches or not

##### Test.util.**match**
Test.util.**match(expect, test, flags)**

run the Javascript string match function on a string test and return the resulting arrays 

Useful for counting the number of occurrence of a pattern using the g flag
and checking if something exists in the code in first place

@param  {String} test   string to match

@param  {String} expect a regex as string

@param  {String} flags  flags for regex

@return {Boolean}       whether the regex matches or not

##### Test.util.**exists**

Test.util.**exists(dict, key)**

Check if a key exists in an object

@param  {object} test   an object

@param  {String} expect key to check for

@return {Boolean}        whether the property is defined or not

##### Test.util.**expect**

Test.util.**expect(test, expected)**

check if test is equal to expected
the test argument, if a string will be striped from it's last newline character

@param  {object} test   an object

@param  {String} exp    another object

@return {Boolean}       whether test deeply equals expected


## Test writing Guidelines

- Unless intended report the errors that occur while running the user's code

```
hist = Test.run_code()
if hist.error:
   print(hist.stdout)
```


   