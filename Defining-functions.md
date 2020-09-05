| Contents |
|----------|
| [Anatomy of a Function](#Anatomy-of-a-Function) |
| [Using a Function](#Using-a-Function) |


The first function in a file is considered the main function that will be the entry point for the program when run.
Any further functions defined can be called from the entry function.

## Anatomy of a Function

Functions are broken down into two main sections separated by the 'function line'. The first section
provides information for the typing of the function for both its parameters and return value. The second
section is where the actual return logic is defined. The function line basically acts as an underline to
highlight function declarations.

```
<name>: <PTYPE> => <RTYPE>  # type declaration
--------------------------  # function line (standard)
<name>: <Var> => <expr>.    # function logic
```

The function line can take two forms. The standard function line is a single line (`---`).
A double line (`===`) denotes the entry function like `main` in *C* etc.

### Parameterless Functions

Probably only useful as an entry function at the moment.

```
main => INT
===========
main => 3 :+ 2.
```
1) `main` - the name of the function
1) `=>` - signifies what a function will return
1) `INT` - the return type
1) `======` - function line (for an entry function)
1) `3 :+ 2` - the return expression (the logic the function returns)
1) `.` - end of function

### Function with Parameters

Actually return something based on inputs!

```
average: INT, INT => INT
------------------------
average: First, Second =>
    (First :+ Second)
    :/ 2.
```
1) `average` - function name
1) `:` - indicates the function has parameters
1) `INT, INT` - the parameter types (there are two integer parameters here)
1) `,` - parameter separator
1) `=> INT` - returns an integer
1) `---` - function line (standard)
1) `First, Second` - the parameter names (matching arity to type declaration)
1) `=> (First...` - return expression (this averages to integers in this case)
1) `.` - end of the function

### Parameter Matching Functions

Add some conditional logic based on parameters. It can either be match specifically by
the value or by a condition in terms of the variables.

#### Value Matching

These matches only trigger on exact values specified in the parameter list.

```
fib: INT => INT
---------------
fib: 0 => 0;
fib: 1 => 1;
fib: X =>
    :+
    (:fib (X :- 1))
    (:fib (X :- 2)).
```
1) `fib: INT => INT` - function declaration with types
1) `---` - function line (standard)
1) `fib: 0 => 0` - if the parameter is 0, return 0
1) `;` - separates different clauses (clauses have different returns based on parameter values)
1) `fib: 1 => 1` - if the parameter is 1, return 1
1) `fib: X =>...` - final clause using a variable if none of the specific parameter matches are successful

#### Condition Matching

A condition that returns either true or false based on the parameters can be used to

```
round: INT => INT
-----------------
round: X ? (X :% 10) :< 5 =>
    X :- (X :% 10);
round: X =>
    (X :+ 10) :- (X :% 10).
```
1) `round: INT => INT` - function declaration with types
1) `---` - function line (standard)
1) `X ? (X :% 10) :< 5` - parameters with a logical condition
    1) `?` - condition symbol (comes after all parameters)
    1) `(X :% 10) :< 5` - condition (clause will trigger if the remainder is less than 5)
1) `X :- (X :% 10);` - the return if the condition is fulfilled
1) `round: X => ...` - the default clause if conditions aren't matched

#### Clause Order

Parameter matching will be attempted from top to bottom, skipping lower clauses if a match is found.

## Using a Function

Once a function has been defined it can used like any other function by using `:` prefix
to indicate that it is a function call along with its parameters in the appropriate order
within an expression.

This can be seen in the `fib` example above where it calls itself recursively. This function could then be used in
an entry method like so
```
main => INT
===========
main => :fib 10.
```
This will return the 10th Fibonacci number (assuming fib is defined further down in the code file)