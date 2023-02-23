# Print explicit polymorphic types in value specifications
> 💡 If you're working on this project at a hacking event,
> please put your name here: **xxx**
* Expertise: ★★★☆☆
* Time: ★★★☆☆
* What needs to be done: [ocaml/ocaml#10437](https://github.com/ocaml/ocaml/pull/10437) added support for the following syntax
    ```ocaml
    val id: 'a . 'a -> 'a
    ```
  which means the same as:
    ```ocaml
    val id: 'a -> 'a
    ```
  This should also be the default way to print out value specifications. This proposal should help users to appreciate the difference between the (universally quantified) type variables in value specifications and the (unification) type variables in regular type annotations (e.g. `(add : 'a -> 'a)`).
