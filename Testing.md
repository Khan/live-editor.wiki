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

# Assertions

These are the methods that can be used to evaluate the results of a user's program. They should only be used within a `test()` function.

## testPrint()

The `testPrint` method evaluates the text of a printed statement and asserts if it matches the expected result. There are a few ways in which you can use a `testPrint` call, all of which are shown below.

    test(function() {
      testPrint( "Strict equals." );
      testPrint( /RegExp equals/i );
      testPrint( true ); // Any print statement will do
      testPrint(function( text ) {
        return text.indexOf( "Hello" ) < 0;
      });
    });

`testPrint` returns `true` or `false`, depending upon if the test passed, or not.

## testInput()

`testInput` inputs the specified text into the next available input (either `input` or `inputNumber`).

    test(function() {
      testInput( "Input String." );
      testInput(function( text ) {
        return text === "Y" ? "N" : "Y";
      });
    });

The default is to take a string and feed that into the input. `testInput` can also take a function (which receives the text of the input prompt as an argument) - the return result is fed into the input prompt.

`testInput` returns `true` if a matching input was found.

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