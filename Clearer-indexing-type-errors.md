> 💡 If you're working on this project at a hacking event,
> please put your name here: **@lukemaurer**
* Expertise: ★★★☆☆
* Time: ★★★☆☆
* What needs to be done:
[ocaml/ocaml#11543](https://github.com/ocaml/ocaml/issues/11543) documents a curious error message from the type checker where the spurious addition of `.` causes a very confusing type error message.
It would be better to clarify in the error message that the typing error has arisen from typing the argument of an indexing operator. This could be extended considerably to allow type errors to report two pieces of information, e.g.:
```
# ListLabels.map ~f:(fun i -> i+1). [1;2;3];;
Line 1, characters 18-32:
                                    - This indexing operator expects a string...
                                    |
                                    v
1 | ListLabels.map ~f:(fun i -> i+1). [1;2;3];;
                      ^^^^^^^^^^^^^^
                      |
                      |- ... this expression should not be a function
```
