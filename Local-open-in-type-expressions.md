> 💡 If you're working on this project at a hacking event,
> please put your name here: **xxx**
* Expertise: ★★★☆☆
* Time: ★★★☆☆
* What needs to be done:
There is a proposal for this in [ocaml/ocaml#9484](https://github.com/ocaml/ocaml/issues/9484) to add the syntax:
```ocaml
type abc_group = Abc.(a * b * c)
```
to be equivalent to:
```ocaml
type abc_group = Abc.a * Abc.b * Abc.c
```
