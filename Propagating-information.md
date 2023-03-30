> 💡 If you're working on this project at a hacking event,
> please put your name here: **xxx**

_This is intended more as an exercise, not as an unstreamable project._
* Expertise: ★★★☆☆
* Time: ★★★☆☆
* What needs to be done:
Programs which use the `Dynlink` module will include references to the `caml_reify_bytecode` primitive (in bytecode) or `caml_natdynlink_globals_inited` (in native code). This information is available when the unit is compiled and can be propagated to cma and cmxa archives so that at link-time the compiler can tell if it's building a Dynlink-consuming application (or the toplevel). If it's not building the toplevel, the structures related to dynlink don't need to be included in the resulting image, in particular, the `CRCS` section becomes unnecessary in bytecode.
Start in `Translmode` to be able to detect whether primitives are used by a module (look for uses of `primitive_declarations`) and alter the appropriate file headers to propagate this information. Note that changing bytecode file formats requires a careful bootstrap cycle before you can rely on the new fields, see the `BOOTSTRAP.adoc` file at the root of OCaml's source distribution.
