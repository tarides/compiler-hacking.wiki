> 💡 If you're working on this project at a hacking event,
> please put your name here: @edwintorok @rokcas
* Expertise: ★★☆☆☆
* Time: ★★☆☆☆
* What needs to be done:
tools/lintapidiff wasn't being tested in CI until recently and had largely bit-rotted. The code has been brought back to a compilable state, but it would be good to update it and get it working in CI.

> `make lintapidiff` incorrectly prints `exception Thread.Exit was not seen in version 4.13.1`, although this exception was added exactly in that version.

It got added in 4.14: https://github.com/ocaml/ocaml/commit/3ff3fcc0c741545bf561d56fd1c353809a062767
I think I might've used the wrong 'git worktree' command (with just one path without also specifying what to check out, which created a 4.13.1 branch off trunk, confusing everything...)

Work in progress:
https://github.com/edwintorok/ocaml/tree/lintapidiff
https://github.com/edwintorok/ocaml/pull/1
https://github.com/ocaml/ocaml/pull/12045

Stdlib.mli gives a lot of warnings due to some exceptions/identifiers being predefined (not in any .mli file) in earlier versions of the compiler.
Discrepancies between *Labels and non-labels variants (common template now, but used to have different functions introduced in different versions in the past).

