## Math & Logic

### Mathematical Operations

The most basic operations one can perform in $\text{Alvin}$ are mathematical. Most operators are functionally identical to their $\text{Lisp}$ counterparts, with the additions of `++` (unary increment), `%` (modulus), `**` (exponentiation), and `//` (integer division). A basic grammar for these expresisons would be as follows:

```
<math-expr> ::= (<binary> | <unary>)
<binary>    ::= (<operator> <operand> <operand>)
<unary>     ::= (++ <operand>)
<operator>  ::= + | - | * | ** | / | // | % | < | > | <= | >= | == | eq
<operand>   ::= <literal> | <variable> | <expr>
```

Note that this grammar only permits unary and binary operations, and that the only unary mathematical operator in $\text{Alvin}$ is `++`. Unary minus does not technically exist in $\text{Alvin}$, but negative numbers can be indicated by a `-`, e.g. `-3`. This is not currently considered an operator. 

### Logical Operations

Logical expressions in $\text{Alvin}$ can be described thus:

```
<logic-expr> ::= (<binary> | <unary>)
<binary>     ::= (<operator> <operand> <operand>)
<unary>      ::= (not <operand>)
<operator>   ::= and | or | xor | nor | nand
<operand>    ::= <logic-expr> | <boolean> | <math-expr>
<boolean>    ::= #t | #f
```

Note again that there is only one unary logical operator, `not`. Mathematical expressions, when evaluated in a logical expression, return `#f` if their output is 0 and `#t` otherwise. Comparison expressions, of course, return `#t` and `#f` by nature.

## Variables & Literals

### Literals

There are only two kinds of literal in $\text{Alvin}$: atoms and lists. Atoms can be essentially anything (numbers, function names, strings), while lists contain any combination of potentially nested lists and atoms to arbitrary depth. The grammar for lists and strings is very simple:

```
<list>   ::= (<literal>*)
<atom> ::= '<char>*
```

A `<char>` can be any alphanumeric or special character. The list (or `LinkedList`) is internally represented as a typical Python list, but is treated the same as a $\text{Lisp}$ list.

Several traditional functions have been provided for manipulating lists:

- `car` returns the head
- `cdr` returns the tail
- `len` returns the length
- `ref` returns the element at a given index
- `elem` checks for the presence of an element passed as the first argument
- `eval` evaluates a literal list as an $\text{Alvin}$ expression
- `cons` returns a new list with the provided element as the `head` and the old list as the `tail`
- `setref` replaces the element at a given index with a provided new element

### Variables

Variables are taken from the set of all strings of characters excluding those reserved in the set `KEYWORDS`, which contains all the reserved words in the language. Thus not only `a`, `x`, and `this_is_a_really_long_example_variable_name`, but also `&` and `~` can be used as variable names.

Variable binding is done through the use of `set` and `update`. The grammars:

```
<set-expr>    ::= (set <variable> <value>)
<update-expr> ::= (update <variable> <value>)
```

`set` is used for variable declaration; `update` is used to modify a variable that has already been declared. Using `set` to reassign a previously declared variable will work, but for readability purposes it is typically better to use `update`. Both `set` and `update` evaluate `<value>` before binding it to `<variable>`; therefore in the expression `(set i (+ 2 3))`, `i` is bound to 5, not `(+ 2 3)`. We shall discuss `set` further in the section on functions.

##### N.B. - The `KEYWORDS` list can be displayed in an interactive interpreter session with the command `keywords`.
