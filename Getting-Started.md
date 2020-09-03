slowSilver is a compiled language written in Ruby and Nasm for a linux environment.

## Prerequisites
* a Linux OS (this has been written on [ArchLinux](https://www.archlinux.org/))
* [Ruby](https://www.ruby-lang.org/)
* [Nasm](https://www.nasm.us/)

As long as you have these installed it should be a simple matter of running the compiler
as shown below (assuming you've cloned the repo).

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