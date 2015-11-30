When users use kodr certain events are logged, bellow is a list

The following events log the state of the user while solving a challenge

Each activity has a start and end time (in UNIx timestamp) inside the ObjectMeta filed in the activity model
This is in addition to the datetime time field that the activity model has

the objectMeta field also has a trialState field which contains the `activeInterface` and the `name` of the activity

trial.solution.run
trial.solution.test
trial.solution.debug
trial.solution.clear
trial.tab.change
trial.interface.focus
trial.session.start
trial.session.end
trial.solution.change
trial.idle
trial.example.run
trial.lookup
trial.event.tab.select
trial.log
 
#### trial.solution.run

Fires whenever user clicks on the run button, it's ObjectMeta is of the form
```
{
  printCount: Number, // number of print statement calls that was made
  runCount: Number,   // number of runs made so far during this session
  error: Boolean,     // whether an error occurred or not
  errorState: {       // the content of the error
    type: String,     // type of error can be either runtime, syntax, or infinit_loop
    name: String,     // python error name
    line_no: Number,  // line the error occurred in
    message: String,  // error message
    step: Number      // number of lines ran
  }
}
```

#### trial.solution.test

Fires whenever user submits the challenge, Is of the form

```
{
  testsCount: Number,     // array of all tests
  failureCount: Number,   // array of failed tests
  passesCount: Number,    // array of passed tests
  testRunCount: Number,   // number of runs made so far during this session
  score: Number,          // score achieved in test
  passed: Boolean,        // whether test passed
}
```

#### trial.solution.debug
Fires whenever the user uses the debugger

```
{
  testsCount: Number,     // count of all tests
  failureCount: Number,   // count of failed tests
  passesCount: Number,    // count of passed tests
  testRunCount: Number,   // number of runs made so far during a session
  score: Number,          // score achieved in test
  passed: Boolean,        // whether test passed
}
```
trial.solution.clear
trial.tab.change
trial.interface.focus
trial.session.start
trial.session.end
trial.solution.change
trial.idle
trial.example.run
trial.lookup
trial.log