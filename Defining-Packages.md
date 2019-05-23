# Defining Packages

Each package can be used a namespace for a set of outputs or functions. By default a standard library of outputs: `p2pkh`, `p2pk`, `p2sh`. Their description can be seen via `lang help <COMMAND>`.

Creating a package is as simple as declaring the package at the start of a file, via

```lisp
(package stdlib)
```

 