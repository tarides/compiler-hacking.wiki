# Project Ideas

These are various project ideas and suggestions for things to explore. They're not all necessarily suitable for upstream submission. That said, very often working on a particular idea frequently leads to an upstreamable idea and/or finds things on the way which do want to be upstreamed.

If you're working on something at a hacking event, do please edit the wiki to add your name at the top of the issue just so that other people can see you are and possibly come and find you!

## Getting started

These are a few suggestions of things to look at which aren't projects per se, but as an exercise to increase familiarity with the compiler and its build system.

If you're already a veteran at this, scroll on to the project suggestions at the bottom!

### Hello, world!

Begin with the classic `print_endline "Hello, world"` in `hello.ml`:
- Compile this program in bytecode, using a compiler you just built (and haven't installed)
- Likewise in native code
- Now extend it to use the Unix library (for example, to print the current date and time with the message), and repeat

### Help!

OCaml's tools pre-date GNU conventions on command line arguments (as with GCC itself), and help is displayed with either `-help` or `--help`. For example:

```
$ ./ocamlopt.opt -h
./ocamlopt.opt: unknown option '-h'.
Usage: ocamlopt <options> <files>
Try 'ocamlopt --help' for more information.
```

Try to extend the driver to support `-h` and then extend this to the other tools. Processing for the command line arguments begins in `Main_args`.

### Exploring the pipeline

An OCaml program goes through various stages, each of them giving rise to an intermediate representation:
- Code is lexed and parsed to give the Parsetree
- The Parsetree is typed to give the Typedtree
- The Typedtree is compiled to Lambda
- In bytecode, Lambda is then synthesised to bytecode operations for the VM
- In nativecode, Lambda is converted to Cmm
- Cmm-to-Cmm transformations (including flambda1) take place
- Cmm is then transformed to Mach
- Mach-to-Mach transformations take place
- Finally, Mach is transformed to Assembler and passed to the architecture's assembler

Both `ocamlc` and `ocamlopt` have various `-d` options (`dparsetree`, `-dtypedtree`, `-dlambda` etc.) which allow these various intermediate representations to be explored. Have a look at these various forms, initially with a simple "hello, world", but then moving on to programs with more than one module, for example comparing the implementation of a tail recursive list function with its non tail-recursive counterpart, etc.

It's also worth trying to find the OCaml type representations of each of these intermediate representations in the source tree!

A few other options you may want to experiment include:
- `-nostdlib` is necessary so that the compiler does not try to use an already installed version of the standard library with which it might be incompatible
- `-nopervasives` makes output programs smaller and may be useful when exploring intermediate representations
- `-S` keeps intermediate assembly file
- `-verbose` Print calls to external commands like the assembler, linker, etc.
- `-pp` to pipe the sources through a preprocessor
- `-ppx` to do likewise with the parsetree, a very important one

In addition, look at `ocamlobjinfo` and `primreq` under `tools/`, see whether you can figure out what they do. Extra note: these two may want to be merged, ultimately.

### Moving primitives

This exercise is definitely not something to try to upstream, but it should hopefully be a good way to explore the build system and hopefully gain some understanding of the interaction of the compiler with its runtime. The outline is intentionally incomplete - you'll almost certainly end up with a broken tree at some point! The various hacking guides in the tree may need consulting too!

The target is to be able to include compilation timestamps in the various file formats (.cmx, .cmxa, .cmxs, .cmo, .cmi, .cma). There are various stages to go through:
- Look at `Unix.gettimeofday` is implemented in the Unix library and "move" this primitive through the runtime. At the end of this, the runtime will have a primitive `caml_gettimeofday` with the same functionality as `caml_unix_gettimeofday` and this primitive should be exposed as `Sys.gettimeofday`.
- Alter the compiler driver, so that `ocamlc -help`, et al all display the current time using `Sys.gettimeofday`
- Start with native compilation, and update .cmx format to include the time the file was compiled
- Extend this further so .cmxa and .cmxs include the _oldest_ timestamp of the modules being compiled
- Now extend this to bytecode and update .cmi, .cmo and .cma
- As an even further stretch goal, instead of using `Sys.gettimeofday`, implement `%start_time` as a 0-arity primitive (see `Lambda.compile_time_constant`)
- Stretching even further, implement the primitive using `Translprim` by altering `Translprim.prim` instead

## Projects

- [[Add-a-format-specifier-for-bytes]] - accepted feature suggestion upstream
- [[Add representation sub-typing|Add-representation-subtyping]] - good project for exploring the value representation and the type checker. Possibly contentious upstream on compatibility grounds, as it would absolutely fix the value representation for types.
- [[Add support for @tailrec annotations|Add support for tailrec annotations]] - upstreamble idea, and a good introduction to attributes and parse tree re-writing
- [[Add top-level directives for some more compiler options|Add-toplevel-directives-for-some-more-compiler-options]] - nice exercise exploring the toplevel and compiler driver command line options, not likely to be upstreamable
- [[Archive manipulation tool|Archive manipulation tool]] - another good introduction to file formats and compiler-libs; more likely to be a separate utility, purely on maintenance grounds
- [[Clearer-indexing-type-errors]] - that the error is extremely unclear is accepted upstream
- [[Command-line-deprecations]] - more complicated manipulation of the command line parsers for the drivers
- [[Command-line-pairings]] - good introduction to the driver interface, and potentially a good upstreamble refactoring
- [[Disambiguating-version-of-dsource]] - potentially very useful upstreamable and a good introduction to the parse tree and warning machinery

- [[Local-open-in-type-expressions]] - accepted feature suggestion upstream
- [[Local-type-definitions]] - upstreamable idea, and a good introduction to the parser and error message logic
- [[More-accessible-errors]] - introduction to the error printing machinery and the driver interface
- [[More-ocamlobjinfo-info]] - good project for exploring file formats and data structures; more likely to yield an external tool than an upstream submission
- [[Print explicit polymorphic types in value specifications|Print explicit polymorphic types in value specifications]] - might be contentious upstream, but a good introduction to looking at the type checker and various parts of the printing machinery
- [[Propagating-information]] - good project for exploring file formats and data structures and `Dynlink`. Possibly suitable for upstreaming, but more an exercise
- [[Restore-lintapidiff]] - useful upstream project, and a good introduction to compiler-libs and git branch management
- [[Shrinkwrap optimisation for native code|Shrinkwrap optimisation for native code]]
- [[Typed-external-declarations]] - upstreamable idea, and a good introduction to the parser and type checker
- [[Warning-on-polymorphic-comparison]] - an interesting idea to pursue, but polymorphic/monomorphic is an argument upstream!
- [[Add a "with" syntax for patterns|Add a with syntax for patterns]] - large project idea
- [[Value specifications in structures|Value specifications in structures]] - large project idea
- [[Automatically insert source location|Automatically-insert-source-location]] - an implicit parameter replaced by the location of the application. Useful for logging and debugging.
- [[Embed data|Embed static data in executables]] - embed data from a file into an executable, without processing the data. Fix complete exe bytecode having no debug information.
- [[Flag to enable warnings by compiler version|Flag-to-enable-warnings-by-compiler-version]] - a variant of `-w +a` that selects only the warnings that a particular version enabled

## Done during a previous hacking session

- [[Dune-build-of-the-compiler]] - very useful for working on the type-checker, but presently limited to 4.x (upstreamed as [ocaml/ocaml#12040](https://github.com/ocaml/ocaml/pull/12040))
- [[Interruptible-structural-equality-for-cyclic-data-structures]] - bug fix, good introduction to the runtime (PR opened at [ocaml/ocaml#12039](https://github.com/ocaml/ocaml/pull/12039))