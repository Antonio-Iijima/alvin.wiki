There are five control structures in $\text{Alvin}$, three of them iterative: `cond`, `let`, `until`, `do`, and `repeat`.

# Iteration

`repeat`, `do`, and `until` all allow iteration and repetition, with increasing degrees of complexity and fine-tuning. We shall adress each individually.

## `repeat`

The grammar for `repeat` is the following:

```
<repeat-expr> ::= (repeat <expr> <number>)
```

`repeat` expressions are the simplest $\text{Alvin}$ iteration structures: the code in `<expr>` is evaluated `<number>` times. That's it.

## `do`

The grammar for `do` is the following:

```
<do-expr> ::= (do (<expr>*) <final-expr>)
```

`do` is slightly more complex than `repeat`. Instead of evaluating an expression *n* times, `do` sequentially evaluates an optional list of expressions, and then returns the value of one final expression. Thus in the case of `(do ((set a 3) (set b (* a 5)) (set a (- b 2))) (a b))`, the output is `(13 15)`. 

## `until`

The grammar for `until` is the following:

```
<until-expr> ::= (until <state> <expr>)
<state>      ::= (<condition> <delta>)
<condition>  ::= <logic-expr> | <math-expr>
<delta>      ::= <update-expr> | <set-expr>
```

This is the most detailed iteration structure. The `<state>` is a tuple of a `<condition>` (which must contain a variable) and a `<delta>` (an expression that modifies the variable in the `<condition>`). Thus an example `until` block that prints all numbers squared from 0-5 (inclusive) would be `(until ((== i 6) (update i (++ i))) (show (** i 2)))`. Note that the variable in the `condition` (in this case `i`) must be declared *before* use in this expression.

# Conditionals

`cond` is the only structure which allows conditional evaluation. Its form is also borrowed from $\text{Lisp}$, and its grammar is relatively straightforward:

```
<cond>        ::= (cond <body>)
<body>        ::= ((<conditional>*) <else>)
<conditional> ::= (<condition> <expr>)
<else>        ::= (else <expr>)
```

During evaluation, the `<condition>` in each `<conditional>` is evaluated sequentially. When one returns `#t`, evaluation stops and the `<expr>` part of the valid `<conditional>` is returned. Thus `(cond (((== a 1) 1) (else 3)))` returns 1 if `a` is 1, and 3 otherwise.

# `let`

`let` is the only way, other than `set` and `update`, for the user to explicitly bind variables. The grammar for `let` is:

```
<let-expr> ::= (let (<binding>*) <expr>)
<binding>  ::= (<variable> <value>)
```

The `<expr>` is evaluated in the environment created by the sequential evaluation of the `<binding>`s, which is nothing more than a list of pairs of variables and their values. These `<value>`s can be any expression, number, function, etc. The `let` expression can be compared to `do` as a more concise version specifically designed for binding a series of values.
