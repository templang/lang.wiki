This is the Wiki for **Lang**, a language built for creating smart transaction outputs in Bitcoin. Though this can be used on any flavour of Bitcoin, Lang is best used on Bitcoin SV.

### Transaction design

Like most Lisp like languages **Lang** also consists of S-expresssions:

```lisp
(expression argument1 arugment2 ...)
```

However, some keywords are unique to **Lang**, from the global scope one can declare variables, functions, outputs, and inputs as follows:

```lisp
(defvar JOE_PUBKEY 0xefefeef)
```
