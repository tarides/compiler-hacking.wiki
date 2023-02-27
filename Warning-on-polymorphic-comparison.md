> 💡 If you're working on this project at a hacking event,
> please put your name here: kit-ty-kate, **xxx**
* Expertise: ★★★★☆
* Time: ★★★☆☆
* What needs to be done:
Previous attempts at [ocaml/ocaml#1642](https://github.com/ocaml/ocaml/pull/1642) and [ocaml/ocaml#9928](https://github.com/ocaml/ocaml/pull/9928). The main thing here is to ensure that the Standard Library remains usable with the new alert enabled.  
After the refusals in [ocaml/ocaml#9928](https://github.com/ocaml/ocaml/pull/9928), the current plan would be to:
  - Have an alert disabled by default (:heavy_check_mark: done in [ocaml/ocaml#9928](https://github.com/ocaml/ocaml/pull/9928))
  - Attach them to all the functions and builtins in the standard library (:heavy_check_mark: done in [ocaml/ocaml#9928](https://github.com/ocaml/ocaml/pull/9928))
  - Propagate the alerts in the AST until the Lambda phase (❌ TODO)
  - Use this new information to raise an alert when the alert is enabled, attached to the function being processed and [when no known monomorphic version of said function has been found](https://github.com/ocaml/ocaml/blob/851b5b9a717000ba81813d3f2e213591ad4c2707/lambda/translprim.ml#L498) (❌ TODO)