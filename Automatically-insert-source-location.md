For logging and debugging, it'd be useful for a function to know where it's called. As an example, an `assert` function for tests, when failing, could pretty-print where it was called.

It's relevant for at least two libraries of the OCaml ecosystem:
 
* `meio`:  formerly known as `eio-console`, this tool uses the runtime events system to monitor `eio` programs and provide insights on how fibers behave (https://github.com/patricoferris/meio). Providing accurate descriptions of where concurrency primitives are called (`Eio.Fiber.fork`, `Eio_mutex.lock`, ..) will be beneficial to the user.
 
* `alcotest`: improved the state of error reporting by automatically providing locations of `Alcotest.check` calls: [Best-effort automatic reporting of the location of `Alcotest.check` mirage/alcotest#366](https://github.com/mirage/alcotest/pull/366). However the method used (callstacks) fail in some situations, for example when the call to `Alcotest.check` is in tail position, or when debug information has been removed from the executable (stripped executable, standalone bytecode executable).

Users can already use macros such as [`Stdlib.__POS__`](https://v2.ocaml.org/api/Stdlib.html#VAL__POS__), but it'd be better to have implicit support from the compiler.

There's a long-lived PR open, with multiple approaches: [Automatically insert source location #126](https://github.com/ocaml/ocaml/pull/126). Time to suggest new ideas? Re-start from scratch?
As noted in the comments, there's a patch for this in LexiFi's compiler.
