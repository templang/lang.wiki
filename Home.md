This is the Wiki for **Lang**, a language built for creating smart transaction outputs in Bitcoin. Though this can be used on any flavour of Bitcoin, Lang is best used on Bitcoin SV.

### Language design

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

