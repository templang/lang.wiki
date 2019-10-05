This is the Wiki for **Lang**, a language built for creating smart transaction outputs in Bitcoin. Though this can be used on any flavour of Bitcoin, Lang is best used on Bitcoin SV.


### Introduction

There are two main features of Bitcoin [transactions](https://en.bitcoin.it/wiki/Transaction) that are of main interest to developers: Input Scripts and Output Scripts.

These two parts of any Bitcoin transaction can be abstracted as a function predicate `f(x)` and its variables `x` for outputs and inputs respectively. These predicates can be extremely complex resulting from composition of many smaller functions together. We'd like to harness this complexity and make it easy for developers to take advantage of this, which is why we created Lang.

### Language design
* Getting Started
  * Primitives
    * Numbers
    * Data
  * Creating Outputs
  * Creating Functions
* Compiling
* Using the Transaction Creator
* Under the hood
  * Creating raw Script functions



Like most Lisp like languages **Lang** also consists of S-expresssions:

```lisp
(expression argument1 arugment2 ...)
```

However, some keywords are unique to **Lang**, from the global scope one can declare variables, functions as follows:

```lisp
(defvar JOE_PUBKEYHASH 0x00000000000000000000000000000000deadbeef)
```
```lisp
(defun isFalse (a) (not a))
```
### Conditionals
The mapping between **Script** and **Lang** in terms of conditionals is pretty trivial. In Script we might see something like the following:
```
OP_6 OP_ADD OP_NUMEQUAL OP_IF OP_3 OP_ELSE OP_5 OP_ENDIF
```
All that does is return 3 if the number on the stack is 3, otherwise 5. In **Lang** we can express this as:
```lisp
(defun foo (bar) 
    (if (= bar 6) 3 5))
```


### Function design
Functions in **Lang** are compiled into Script byte code individually, they are essentially a machine that use the top 
n items on the stack as the 

**TODO: Finish this**


#### Return keyword
Unlike normal programming languages the return keyword does not return a value, rather it marks the entire transaction as invalid, it's a direct map to an OP_RETURN. It helps when one needs to exit out of a complex series of steps:

```lisp
(defun isBig (a)
    (if (> a 10000)
       true
       return)
```
Any transaction that uses this actual function will only be redeemable if the provided value is greater than 10000. Otherwise, the entire transaction will be marked invalid. Be very careful when using return. 

### Recursion
Though functional composition is allowed recursion is allowed if it completes in a limited amount of time. For example, the following is considered a valid recursive call.

```lisp
(defun sum (a b)
    (if (> 10 a)
        (+ a (sum a (-- b)))
        0))

(output0 (a) (fib a 10))
```

This will assemble a transaction where the first item on the stack is used normally, but the second parameter is a user defined upper bound on the amount of steps a specific transaction can have.

