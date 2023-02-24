> 💡 If you're working on this project at a hacking event,
> please put your name here: **xxx**
* Expertise: ★★☆☆☆
* Time: ★★☆☆☆
* What needs to be done:
There's a performance benefit to have `external` declarations in headers, but the type has to be duplicated which is potentially error prone. The idea here would be to allow statements such as
`external compare : int -> int -> int = Stdlib.compare` to replace the existing definition of `Int.compare`. This will involve extending the syntax to allow the new form and then ensuring that the type given in the declaration unifies with the value's type. This can then be used throughout the Standard Library to expose primitives safely.
