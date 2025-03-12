The implementation of functions is one of the most fundamental and interesting  aspects of any programming language that does it at all. $\text{Alvin}$ is no exception.

# Declaration

## Named Functions

Function declaration should be fairly familiar from $\text{Lisp}$:

```
<function-expr> ::= (def <name> <parameters> <expr>)
<parameters>    ::= (<variable>*)
```

Function `<name>`s are strings, same as regular variables. Parameters are optional, parentheses are not; a function with no parameters must be written `(def f () (+ 1 2))`. 

## Anonymous Functions

Anonymous, or $\lambda$ functions, have an identical syntax to $\text{Lisp}$:

```
<lambda-expr> ::= (lambda <parameters> <expr>)
```

While it is indeed possible to 'name' a lambda function, through the use of such a construction as `(set f (lambda (x) (+ x 1))`, if you wish to reuse a function it is generally better to use `def` to name it directly. Important exceptions, particularly closures and currying, will be covered in the following sections.

# Binding & Scope

$\text{Alvin}$ is a dynamically scoped language. So far, we have covered three separate instances of binding values it makes available: `set`/`update` for single variables, `let` for multiple variables in sequence, and the implicit binding of function parameters. As we are about to discuss the binding and execution of functions, we should begin by providing an overview of how the Environment is implemented.

### The Environment

The Environment data structure is the backbone of the $\text{Alvin}$ interpreter. It is internally represented using a stack of dictionaries. The dictionaries and their hierarchy in the stack correspond to the scopes, which are created and destroyed as the program is evaluated.

During the evaluation of a function, `do`, `until`, or `let`, a new local scope is created and added to the Environment stack. All declarations are bound (passed arguments to parameters, any `set` or `update` statements in a `do` or `until` block, and all `let` bindings). Functions have some additional work on account of $\text{FUNARGs}$ (see next segment), but this is the basic structure. Once the evaluation of the body of the expression is complete, the top scope (i.e. the most recently pushed scope) is popped off the stack, and evaluation proceeds without it.

Variables declared in a given scope are visible to all lower scopes. If a variable is not declared in the current scope, the interpreter will search for its nearest occurrence through the higher scopes in order. This is very important for the implementation of closures discussed in the next section.

- N.B. - The Environment can be viewed from an interactive interpreter session via the special `debug.env` command.

# The $\text{FUNARG}$ Problem

The $\text{FUNARG}$ problem concerns handling functions passed as arguments or returned as return values. This problem can take two possible forms: upward and downward. Solutions to this problem vary greatly across languages. $\text{Alvin}$'s is fairly unique.

### Function IDs and $\text{FUNARG}$ Access

Functions in $\text{Alvin}$ are internally implemented as objects. When an $\text{Alvin}$ function is created, whether by being defined with `def` or constructed and returned by another function, it initializes with a unique 15-digit ID or tag, e.g. `id:699082600495941.f`. Functions then use their ID to index a special dictionary `FUNARG`, where function IDs are the keys and Environments are the values. Every function has its own personal Environment in this dictionary. Although the entry in `FUNARG` is added when the function is created, nothing is contained in a function's `FUNARG` environment until the function is called at which time its parameters are bound to their arguments.

Now all this is not very useful, except when a function is about to return another function. If a function detects that its return value is of the `Function` type, it sets the output function's ID to be its own - effectively giving it access to its own scope; calls the output function's `refresh_id()` method, which gives it a new ID and binds the new ID to the old ID's Environment, thus saving a replica of the parent function's Environment as its own; and then saves all the arguments of the parent function used in the output function.

It is highly recommended to explore the code in the `/datatypes.py` file for a thorough understanding of this interaction. Regardless, we now have enough information to see how $\text{Alvin}$ addresses both $\text{FUNARG}$ problems.

- N.B. - The `FUNARG` dictionary can be viewed from an interactive interpreter session via the special `debug.funarg` command.

## The Downward $\text{FUNARG}$ Problem

The downward $\text{FUNARG}$ problem concerns functions passed as parameters to other functions - that is, passed *down* into a lower scope. As previously mentioned, all variables are visible to lower scopes. Thus the following, which can be found in `/examples/downward_funarg.alv`:

```
(def f (a b) (+ a b))
(def g (fun x) 
  (do ((set y 2))
    (fun x y)))
```

When run:

```
>> f
<f>
>> g
<g>
>> (g f 4)
6
```

Because $\text{Alvin}$ uses shallow binding, the parameters `a` and `b` in `<f>` are not bound until `<f>` is called in `<g>`, at which point they are bound to 4 and 2.

## The Upward $\text{FUNARG}$ Problem

The upward $\text{FUNARG}$ problem poses a much greater challenge than the downward $\text{FUNARG}$ problem. It concerns the handling of functions returned *upward* from a function. If a function is to be returned from another function, what do we do if it references a variable from its parent's scope after its parent has finished execution? Consider the following examples, which can be found in `/examples/curry.alv`:

```
(def add (a b) (+ a b))

(def curry (fun) 
  (lambda (x)
    (lambda (y) (fun x y))))

>> (curry add)
<lambda (x) (lambda (y) (fun x y))>
```

The function `add` is passed in to `curry` and then returned as part of a lambda function. This lambda function is special: it remembers that `x` is actually `add`, even though its parent, `curry`, is gone. `x` is still a free variable; thus:

```
>> (set plus (curry add))
>> plus
<lambda (x) (lambda (y) (fun x y))>
>> (plus 1)
<lambda (y) (fun x y)>
>> ((plus 1) 2)
3
>> (set increment (plus 1))
>> increment
<lambda (y) (fun x y)>
>> (plus 1)
<lambda (y) (fun x y)>
>> (increment 5)
6
>>
```

To use the first line as an example, when `(set plus (curry add))` returns, the `fun` variable in the last line of the `curry` function (i.e. the lambda function within the main lambda that gets returned) is bound to `add`, meaning that the only free variables are the parameters `x` and `y`.

- N.B. - $\text{Alvin}$ has a basic garbage collector for functions, which deletes entries in the `FUNARG` dictionary when the given function can no longer be accessed (i.e. has no remaining references).

## Closures

Closures are the natural consequence of many complete downward $\text{FUNARG}$ solutions, and this is no exception. Consider the following code found in `/examples/closures.alv`:

```
(def ctr (n) 
  (lambda () (do ((update n (+ n 1))) n)))
```

This is a basic counter in $\text{Alvin}$ using a lambda function and a `do` block. When run:

```
>> (set c (ctr 0))
>> (c)
1
>> (c)
2
>> (set c2 (ctr 0))
>> c2
<lambda () (do ((update n (+ n 1))) n)>
>> (c2)
1
2
>> (c)
3
```

Note that here we use `set`, not `setf`; for the closure to work, we must evaluate (ctr 0) immediately, so that subsequent calls can evaluate the function it returns with its own `FUNARG` Environment already created. Here the utility of function IDs becomes apparent, as without them the two closures would conflict in the `FUNARG` dictionary.