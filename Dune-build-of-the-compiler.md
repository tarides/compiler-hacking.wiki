> 💡 If you're working on this project at a hacking event,
> please put your name here: **xxx**
* Expertise: ★★☆☆☆
* Time: ★★☆☆☆
* What needs to be done:
`dune build @libs` is working on the 4.14 branch of the compiler, but trunk has diverged hugely. This will be mostly down to refactorings taking place in the main build system.
The target is the `./configure && dune build @lobs` should succeed quietly and enable Merlin support in the editor for the compiler.
