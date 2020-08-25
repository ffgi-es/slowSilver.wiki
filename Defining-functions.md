| Contents |
|----------|
| [Anatomy of a Function](#Anatomy-of-a-Function) |
| [Using a Function](#Using-a-Function) |


The first function in a file is considered the main function that will be the entry point for the program when run.
Any further functions defined can be called from the entry function.

## Anatomy of a Function

### Parameterless Functions

Probably only useful as an entry function at the moment.

```
INT main => 3 :+ 2.
```
1) `INT` - the return type
1) `main` - the name of the function
1) `=>` - signifies the start of a return expression
1) `3 :+ 2` - the return expression (what the function returns)
1) `.` - end of function

### Function with Parameters

Actually return something based on inputs!

```
INT average: INT First, INT Second =>
    (First :+ Second)
    :/ 2.
```
1) `INT` - the return type
1) `average` - function name
1) `:` - indicates the function has the following parameters
1) `INT First` - first parameter (integer type)
1) `,` - parameter separator
1) `INT Second` - second parameter (also an integer)
1) `=>` - start of the return expression
1) `(First...` - return expression (this averages to integers in this case)
1) `.` - end of the function

### Parameter Matching Functions

Add some conditional logic based on inputs

```
INT fib: 0 => 0;
    fib: 1 => 1;
    fib: INT X =>
        :+
        (:fib (X :- 1))
        (:fib (X :- 2)).
```
1) `INT` - return type (only required at the start)
1) `fib:` - function name with parameters
1) `0 => 0` - if the parameter is 0, return 0
1) `;` - separates different clauses (clauses have different returns based on parameter values)
1) `1 => 1` - if the parameter is 1, return 1
1) `fib: INT X =>...` - final clause using a variable if none of the specific parameter matches are successful

Parameter matching will be attempted from top to bottom, skipping lower clauses if a match is found.

## Using a Function

Once a function has been defined it can used like any other function by using `:` prefix
to indicate that it is a function call along with its parameters in the appropriate order
within an expression.

This can be seen in the `fib` example above where it calls itself recursively. This function could then be used in
an entry method like so
```
INT main => :fib 10.
```
This will return the 10th Fibonacci number (assuming fib is defined further down in the code file)