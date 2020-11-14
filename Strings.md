slowSilver supports printing and concatenating strings.
Escaped characters haven't been tested and won't work.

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

`:print` always prints to the standard output, there is no way to direct it
elsewhere at the moment. It also returns an integer (0) at the moment just to
make return values simpler for the entry function. This may change in the future.