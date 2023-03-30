> 💡 If you're working on this project at a hacking event,
> please put your name here: **xxx**

_This is intended as an exercise or for interest, rather than as an unstreamable project._
* Expertise: ★★☆☆☆
* Time: ★★☆☆☆
* What needs to be done:
Various PRs in the past have tried to extend `ocamlobjinfo` to be more universal (see [#463](https://github.com/ocaml/ocaml/pull/463) and [#9159](https://github.com/ocaml/ocaml/pull/9159)). In a similar vein to [[Archive-manipulation-tool]], it'd be interesting to be able to report precisely which version of the compiler artefacts are from or even to have a universal tool which can read any version.
Such a tool is likely to be too heavyweight on compatibility for the core distribution itself, but it may be fun to see how much information is needed to be able to read multiple versions of the file formats as an external tool.

One other maybe more likely upstreamable possible task would be to try to merge `tools/primreq` into `ocamlobjinfo`.
