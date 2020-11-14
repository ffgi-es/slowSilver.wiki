Local variables can be declared within a clause in order to
avoid repeating logic.

## Declaring Variables

A variable is defined with the following notation:
```
  Var <= 3 :+ 2,
```
1) `Var` - the name of the variable
1) `<=` - the assignment token (indicating the expression afterwards
is effectively being put into the variable)
1) `3 :+ 2` - the expression being put into the variable. This is
evaluated once and the result is stored to be passed to later expressions.
1) `,` - a separator indicates the end of this statement (makes more sense
in the context of a function declaration.

Once a variable has been declared, it cannot be changed: all variables are
immutable.

## Local Function Variables

Within a function is the only context in which declaring
variables is available (makes
sense as it is basically the only context that exists in the whole language).

Variables are declared within the the return of a clause, before 
defining the return expression. Eg.
```
main => INT
===========
main =>
    A <= 3,
    A :+ 5.
```
the variable `A` is defined to simple be 3, this is followed by the actual
return expression at the bottom that uses the value of `A` and 
adds 5 to it; so this program simply returns 8.

### Using parameters

Parameters from that are defined in the clause can be used in the definition
of the variable value. They would be a little useless otherwise. Eg.
```
main => INT
===========
main => :do_something 2 3 4.

do_something: INT, INT, INT => INT
----------------------------------
do_something: X, Y, Z =>
    This <= (X :- 1) :* Y,
    That <= (Z :* This),
    That :% This.
```
Variables can also be used in definitions of later variables.
Variables are evaluated in the order they are defined.

## Variable Typing

The type of a variable is inferred from the expression that
defines it.