# Shrinkwrap optimisation for native code
> 💡 If you're working on this project at a hacking event,
> please put your name here: **xxx**

_This is an old proposal which may need updating/closing for OCaml 5.0_

* Expertise: ★★★★☆
* Time: ★★☆☆☆
* What needs to be done: Prologue/epilogue code need only be inserted around the parts of a function's body that actually use the stack. This would make the common case of caml_apply{1,2,3,N} a bit shorter.
