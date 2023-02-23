# Add support for `[@tailrec]` annotations
> 💡 If you're working on this project at a hacking event,
> please put your name here: **xxx**

* Expertise: ★★★☆☆
* Time: ★★★☆☆
* What needs to be done: The `[@tailcall]` annotation (added in OCaml 4.03) makes it possible to ensure that individual calls are in tail position.  However, it's often more convenient to annotate function bindings (e.g. `let rec` groups) rather than individual calls.  For example, we might annotate `foldl` as follows:
   ```ocaml
   let rec foldl [@tailrec] = fun op acc -> function
      [] -> acc
    | x :: xs -> try foldl op (op x acc) xs with Not_found -> assert false
   ```
   or perhaps
   ```ocaml
   let rec foldl = fun op acc -> function
      [] -> acc
    | x :: xs -> try foldl op (op x acc) xs with Not_found -> assert false
   [@@tailrec]
   ```
   The suggested approach is to implement `[@tailrec]` in terms of `[@tailcall]`.
