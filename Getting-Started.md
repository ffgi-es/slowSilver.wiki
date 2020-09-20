slowSilver is a compiled language written in Ruby and Nasm for a linux environment.

## Setup
Follow the instructions in the [README.md](https://github.com/ffgi-es/slowSilver/blob/master/README.md)
to setup the compiler and its prerequisites.

## Running slowSilver

Start by creating a slowSilver code file.

> example.sag
```
main => INT
===========
main => 3 :+ 2.
```

With above code file saved you should be able to run the compiler like so while in
the root repository directory
```sh
$> ./slwslvr example.sag
```

This will create an executable file `a.out`.
Assuming everything went well the file can be run using
```sh
$> ./a.out
```

The above code will return the exit code 5.