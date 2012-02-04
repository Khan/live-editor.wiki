There are a number of testing methods that can be used to validate the user's code.

# test()

All assertions should be within a test() callback. Each test() method will re-run the user's code for analysis, after which the assertions within the test() callback will be run.

    test( ["Test Name",] function() {
        // assert, isEqual, etc. go in here.
    });
    
    // For example:
    test( "Test with 5" function() {
        isEqual( makeNumber(), 5, "makeNumber() returns 5." );
    });

# testIO()

If you wish to test the I/O of a program you'll need to set up a separate test structure separate from the other `test()` calls. A call to `testIO()` will execute the entire program and evaluate the output and inject input, where appropriate. A call to `testIO()` is not compatible with a call to `test()`, you will need to run these operations separately (as `testIO()` needs to inject the expected output and input statements ahead of time, whereas `test()` runs after the program has finished executing).

    testIO([
      { print: "Strict equals." },
      { print: /RegExp equals/i },
      { print: true }, // Any print statement will do
      { input: "Input string" },
      { inputNumber: Number }, // Inputs a number
    ]);
    
    // For example:
    testIO([
      { input: "John" },
      { input: "Resig" },
      { print: /John Resig/ }
    ]);

All testIO commands must be specified in order. If an unexpected command is found (such as an extra print statement) then an error message will be thrown and the execution will continue.

# Assertions

These are the methods that can be used to evaluate the results of a user's program. They should only be used within a `test()` function.

## isEqual()

`isEqual` is the default comparison test that you'll want to make (as it provides the greatest amount of context for the user). It takes two values and performs a `===` comparison between them, passing if the comparison is true.

    // Example method signature
    isEqual( valueA, valueB, msg )
    
    // For example:
    isEqual( typeof name, "string", "Name contains a string." );

## assert()

`assert` takes a single value and passes if the value is truth-y (e.g. the value of `!!value`).

    // Example method signature
    assert( value, msg )
    
    // For example:
    assert( typeof name === "string", "Name contains a string." );