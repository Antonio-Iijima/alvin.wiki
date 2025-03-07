The chief power of $\text{Alvin}$ is its ability to extend itself easily. The programmer can either add functions to the `/extensions.py` file, or use the `@start` and `@end` markers to define a new function, in Python, from an interactive session, and then test it without ever restarting the interpreter. For example, after loading the `/examples/closures.alv` file:

```
>> @start
def loop(for_, i, in_, range_, start, stop, step, contents):
   import interpreter
   for i in range(start, stop, step):
      interpreter.evaluate(contents)
@end
>> (set c (counter 0))
>> (loop for i in range 0 10 1 (show (c)))
1
2
3
4
5
6
7
8
9
10
>>
```
The `loop` function is now a part of the $\text{Alvin}$ programming language. This powerful feature can be used to dynamically test DSLs and experimental syntax, or simply (as in this instance) to import the syntax of a more familiar language.


# More Built-in Functions

## Predicates

Predicates are built-in functions identifiable by a terminal `?`. There are six of them in $\text{Alvin}$:

- `null?`
- `atom?`
- `string?`
- `list?`
- `number?`
- `bool?`

They are all unary and return `#t` if their argument is of the specified type.

## Other Functions

- `usrin` gets user input from the command line, with a specified string as a prompt; it is an essential for interactive programs
- `del` allows the programmer to manually delete a variable or function
- `show` prints the value of its input
- `quote`, abbreviated to `'`, returns its argument as a literal

```
<usrin> ::= (usrin <prompt>)
<del>   ::= (del <variable>)
<show>  ::= (show <expr>)
<quote> ::= (quote <expr>) | '<expr>
```

## Command line tools

- `python` evaluates the proceeding expression using the Python interpreter and syntax.
- `help` displays a textbox with some helpful information