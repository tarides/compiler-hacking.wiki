> 💡 If you're working on this project at a hacking event,
> please put your name here: **xxx**
* Expertise: ★★☆☆☆
* Time: ★★☆☆☆
* What needs to be done:
As with `let module` and `let exception`, it would be nice to have `let type` for type declarations which are local to an expression.
OCaml already supports:
```ocaml
let open struct
  type t = (* ... *)
end in
(* ...*)
```
so this could be implemented as syntactic sugar for a local open.
