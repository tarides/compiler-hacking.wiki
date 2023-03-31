> 💡 If you're working on this project at a hacking event,
> please put your name here: **your name**
* Expertise: ★★☆☆☆
* Time: ★★☆☆☆
* What needs to be done:
The aim is to be able to issue this in the toplevel:
```ocaml
let rec x = 1 :: x in x = x
```
but still be able to interrupt the toplevel with CTRL+C. [ocaml/ocaml#3921](https://github.com/ocaml/ocaml/issues/3921) contains a strategy for solving this.


This is actively being worked on:
- [Poll for actions in structural equality loop. #12039](https://github.com/ocaml/ocaml/pull/12039)
- [Interruptible compare.c #12128](https://github.com/ocaml/ocaml/pull/12128)