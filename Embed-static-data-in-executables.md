Embedding data or resources in the executable can be useful in several contexts (non-exhaustive):
- embedding static resources for a standalone web server (CSS, JS, images files);
- embedding scripts.

Embedding data is reasonably equivalent to have the data written as an escaped string in OCaml code, however it is much more convenient for the programmer. The data can be found in an external file, so can be inspected and dealt with traditional tools (no one likes hexadecimal encoded PNGs or JavaScript in their OCaml source).

There are several libraries in the OCaml ecosystem to achieve this [mirage/ocaml-crunch](https://github.com/mirage/ocaml-crunch), [johnwhitington/ppx_blob](https://github.com/johnwhitington/ppx_blob), [panglesd/embedding-binaries-poc](https://github.com/panglesd/embedding-binaries-poc), but the main problem is that if the data is embedded as a string, the compiler has to parse it. It can easily choke and stop on large files. The goal is to have a mechanism to embed this data read-only in the executable, without the compiler having to process it.

There's a project called [`incbin`](https://github.com/graphitemaster/incbin), mapping over an assembly instruction, to help with that. There was an attempt to use it in OCaml and flexlink. A workaround is required for MSVC and Visual Studio on Windows, using resource files instead. `objcopy` could also work, but it's not portable.

The first use-case for the compiler was for standalone bytecode executables generated with `-output-complete-exe`. They are stripped (the debug info is removed), because the bytecode is given to the C compiler, which would itself need a mechanism to embed static data. Having this feature could help.

- [Enable debug info in "complete" bytecode binaries under Linux #10654](https://github.com/ocaml/ocaml/pull/10654)
- [Add "incbin" functionality #93](https://github.com/ocaml/flexdll/pull/93)

An interface to embed static data in ocaml source code using extension points could look like this:

```ocaml
let logo : string = [%ocaml.embed "logo.jpg"]
```

I suggest looking at [N3017
`#embed` - a scannable, tooling-friendly binary resource inclusion mechanism](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3017.htm), the proposal adding the `#embed` macro in C23. There's more explanations, and possible extra parameters that may be interesting to us. There's [no support yet](https://en.cppreference.com/w/c/compiler_support/23) in mainstream compilers. One could also look at implementations in Go, not sure if Rust's [`include_bytes!`](https://doc.rust-lang.org/std/macro.include_bytes.html) does the right thing.