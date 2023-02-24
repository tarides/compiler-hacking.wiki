> 💡 If you're working on this project at a hacking event,
> please put your name here: **xxx**

_This is intended as an exercise, rather than necessarily as an upstreamable feature_
* Expertise: ★★★★☆
* Time: ★★★★☆
* What needs to be done:
The target here is to be able to coerce a value one type to another as long as the _representation_ of the type is a sub-type of the other.
A first step for this might be to add coercion between variant types which are sub-types of each other (in effect, this means that one variant is a _prefix_ of the other). The journey begins in `Typecore` - have a look for the various places where `Pexp_coerce` is handled and also at `Ctype.subtype`. This first version is more akin to the coercing of private basic types (e.g. `private int`) to the base type and should then allow:
```ocaml
type t = A | B
type u = A | B | C
let v_t : t = A
let v_u : u = (v_t :> u)
```
This first step might be suitable for upstreaming. The second step is more interesting and thus potentially more contentious! Consider
```ocaml
type t = A | B of int
type u = A of int | B | C of y
```
The coercion of `t` to `u` is given by the following OCaml function:
```ocaml
let u_of_t = function
| A -> B
| B v -> A v
```
but what we should like is to be able to have:
```ocaml
let u_of_t x = (x : t :> u)
```
The type checker must obviously reject things like `x : u :> t` (there are more constructors in `type u`), but there are some more subtle examples:
```ocaml
type t1 = A | B of int
type t2 = A | B of string
type t3 = A | B of bool
```
where we would expect `(x : t1 :> u)` but not `x : t2 :> u` (since the representation of the first non-constant constructor differs) but we would expect `(x : t3 :> u)` and `(x : t3 :> t1)` but not `(x : t1 :> t3)`.
