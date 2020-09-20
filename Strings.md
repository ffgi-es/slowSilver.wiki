slowSilver supports printing and concatenating strings.
Escaped characters haven't been tested and most likely won't work.

String are declared using single quotes (`'`). There are currently
two built in functions that accept strings:
- `:print` - print a string to the standard output
- `:concat` - concatenate two strings

```
main => INT
===========
main => :print ('Hello,' :concat ' World!').
```
This will output
> Hello, World!