# Add a "with" syntax for patterns

> 💡 If you're working on this project at a hacking event,
> please put your name here: **xxx**

_This is an old large project proposal from Jeremy Yallop._

## Outline

This project is to add a "with" syntax for pattern guards to OCaml.
This has previously been implemented in the
[ocaml-patterns](http://code.google.com/p/ocaml-patterns/wiki/PatternGuards) pre-processor. Old code for this as a camlp4 extension lives at [jaked/patterns](https://github.com/jaked/patterns).

A `with` guard is similar to a `when` guard except that instead of
matching an expression against `true` it can match an expression
against any pattern. This also allows `with` guards to bind variables
for use in the case's expression.

## Examples

The following example calls `lookup` on the matched `x` and then
checks that the result matches `Some v`. This `v` can then be used
in the case expression.

```ocaml
match e with
  Var x with Some v = lookup x env -> v
| Var x -> failwith ("Unbound variable " ^ x)
| Const v -> v
```

With guards can also be used with or-patterns to bind variables:

```ocaml
match x with
  Foo(y, z)
| Bar y with z = 3 -> y + z
```

or similarly:

```ocaml
let f (Some x | None with x = 0) = x
```

## Things to do

### Add with guards to the parser and parsetree

* Expertise: ★★☆☆☆
* Time: ★★☆☆☆
* What needs to be done:
  Add a `with <pattern> = <expression>` production to the parser.
  This should be placed wherever a `when` guard is allowed. This
  will require adding a constructor for with guards to the parsetree.

### Add with guards to or-patterns in the parser

* Expertise: ★★☆☆☆
* Time: ★★☆☆☆
* What needs to be done:
  `with` guards should also be allowed on or-patterns, even though
  `when` guards are not allowed on them . We will only (for now) allow
  exhaustive patterns for `with` guards on or-patterns, so the
  reasons for not allowing `when` guards on them do not apply.

### Add translations for with guards to typecore.ml

* Expertise: ★★★☆☆
* Time: ★★★☆☆
* What needs to be done:
  The guards must be typechecked and translated into the typedtree
  in typecore.ml.

### Add check for exhaustivity of or-pattern with guards

* Expertise: ★★★☆☆
* Time: ★★☆☆☆
* What needs to be done:
  The exhaustivity checker (parmatch.ml) should be used to check that
  with guards on or-patterns are exhaustive.

### Add with guards to the pattern matching engine

* Expertise: ★★★★☆
* Time: ★★★★☆
* What needs to be done:
  The actual compilation of with guards would be done in bytecomp/matching.ml.
  This file is complicated, and it helps to read the paper that is referenced
  in the comments at the top of the file.
