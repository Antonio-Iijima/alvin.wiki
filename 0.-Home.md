# Alvin: The Language

## What is Alvin?

Alvin is a self-extensible metaprogramming language. The initial idea for this project can be credited to the implementation of Lisp outlined in the essay *The Roots of Lisp*. It was developed in large part over the course of __CSCI 370: Programming Languages__ under Dr. Saverio Perugini.

## Basic Syntax

Alvin uses a Lisp-like syntax: all expressions are fully parenthesized and use prefix notation (often referred to as Cambridge Polish Notation). The following documentation attempts to provide an overview of the entire language.

- N.B. - The provided grammars adhere to a very informal EBNF. Assume `(` and `)` are literal, `*` after a nonterminal indicates 0 or more occurrences, and `|` is the metacharacter 'or' unless otherwise specified.