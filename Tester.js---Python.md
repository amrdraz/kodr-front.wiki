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
imports the io module inorder to use StringIO to mock input stream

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

##### Brython_Tester.**set_code(String)**
   
sets code to run test against, used internally when running the tests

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


##### Brython_Tester.**unset_input**

resets input stream back to normal input behavior (prompt user) used internally by the kodr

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

##### Brython_Tester.**run_test**

Runs the test code that used internally to evaluate challenges

##### Brython_Tester.**add_test**

Append an additional test to the report used internally by all test methods bellow

##### Test.ok

Test.**ok([Object] | [message:Sting][, score:Number][, tag:String])**

Adds a passing test to the report with message, score and tag

All fields are optional can take a dictionary with the values

@param (String) message  message to write on success or fail default "Test Passed"
@param (Number) score    score awarded for test
@param (String) tag      tag associated with this test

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

```
   Test.fail()
   Test.fail("Sorry you're missing a test case :)")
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
The tests passes based on wether the test argument is deeply equal to the expected argument

follows similar rules to Test.assert and Test.ok with the addition of an argument expect meant to test against expected value.
can be used to compare any value but mostly used for string comparison
the test value if string will be stripped of its last new line character (since print in python appends a newline character.

The default message of expect in case was not overwritten is "Expected {test value} to equal {expected value}

Example

```
   Test.expect(1,1)
   Test.expect(True,True, 10)
   Test.expect({
       "test": "Hello There",
       "expect": "Hello There"
       "message": "success",
       "fail_message": "fail",
       "score": 10,
       "tag": "tag",
   })
```

Test.**expect_for**

Brython_Teser.**matches**

Brython_Teser.**contains**

Brython_Teser.**exists**

Brython_Teser.**on_test_error**

Brython_Teser.util.**matches**

Brython_Teser.util.**match**

Brython_Teser.util.**exists**

### Examples of using Test in challenges


   