The OCaml website has full instructions for installing `opam` in order to _get_ OCaml itself. The current instructions are intended for actually _building_ the compiler.

Note that these instructions expound the full instructions as found in the [`README`](https://github.com/ocaml/ocaml/blob/trunk/README.adoc), [`README.win32`](https://github.com/ocaml/ocaml/blob/trunk/README.win32.adoc), [`INSTALL`](https://github.com/ocaml/ocaml/blob/trunk/INSTALL.adoc) and [`HACKING`](https://github.com/ocaml/ocaml/blob/trunk/HACKING.adoc) documents at the root of the OCaml source distribution.

## Machine preparation

### Linux / WSL

- OCaml requires `make` and `gcc` which are provided by commands such as `sudo apt install build-essential git` or `dnf groupinstall "Development Tools"`

### macOS

- There are multiple ways of getting packages on macOS: the easiest is to install [Homebrew](https://brew.sh/) which will also ensure that you have the required Xcode command-line Tools for macOS.

### **Native** Windows

If you've not hacked on OCaml before, and you're after experimenting with the compiler itself, rather than hacking on Windows-related features, you may have a better time [enabling WSL on your machine](https://learn.microsoft.com/en-us/windows/wsl/install), installing Ubuntu in as a WSL2 distribution and following the Linux instructions.

- `git` is best provided by [Git for Windows](https://gitforwindows.org/), rather than using Cygwin's
- OCaml's build requires a Unix-like shell for which we use [Cygwin](https://www.cygwin.com/). You'll need to download `setup-x86_64.exe` and install it (usually to `C:\cygwin64`). Ensure you select at least the following packages: (it's easier to change package view to "Full" and use the Search):
  - `autoconf`
  - `make`
  - `mingw64-x86_64-gcc-core` (**not** the main `gcc-core` package)
- OCaml on Windows can either use GCC (an open source compiler suite from the GNU project) or Microsoft's Visual Studio 2015+. Note that at present, OCaml 5 cannot be built using Visual Studio, although there is a [Draft PR](https://github.com/ocaml/ocaml/pull/11835). If you want to try out OCaml 5 with MSVC, you must use at least Visual Studio 2022 17.5. You don't need the full IDE, but these packages are required:
  - Just-in-Time debugger - not compulsory, but recommended for hacking on the runtime!
  - MSVC v143 - VS 2022 C++ x64/x86 build tools (Latest) - the precise name of this varies
  - Windows 11 SDK (10.0.22000.0) - the precise version varies; pick the latest
  - C++/CLI support for v143 build tools (Latest) - again, the precise version varies; needs to match the build tools

## Cloning the repo

It's not compulsory, but if you don't have a GitHub account, it's worth signing up for one. It's similarly not compulsory to fork the repository, but it's worth doing. Visit https://github.com/ocaml/ocaml and select the "Fork" (GitHub has [comprehensive documentation](https://docs.github.com/en/get-started/quickstart/fork-a-repo)).

Having done this, you can now clone the repository to your machine, either through HTTPS:

```
git clone https://github.com/dra27/ocaml.git
```

Or (recommended), if you have uploaded your ssh key go GitHub, through SSH:

```
git clone git@github.com:dra27/ocaml.git
```

Then:

```
cd ocaml
git remote add -f upstream https://github.com/ocaml/ocaml.git
```

(or its ssh-based counterpart)

Replacing `dra27` with your GitHub ID. It's worth adding ocaml/ocaml as an addition Git "remote" so that you can easily pull in upstream changes which are made to the compiler.

If you're building on Windows, you also need to run:

```
git submodule update --init flexdll
```

which initialises an extra component required by the Windows ports of OCaml.

## Building the compiler

### Linux / macOS / WSL

It should then be sufficient to run the following in your clone:

```
./configure
make -j
```

Assuming both commands complete without error, you could run the testsuite:

```
make -C testsuite all
```

(if you have GNU parallel, it's much faster to run `make -C testsuite parallel`)

and you can access a toplevel for the compiler you just built by running

```
make -j runtop
```

(if you were wondering, `-j` tells `make` how many jobs it is allowed to run in parallel. For running the toplevel this option will be helpful only for the first run where there might be things to compile but it shouldn't be very useful for further runs so you can save yourself the three characters.)

Congratulation! You're ready to start hacking!

### Windows

You'll need to launch a Cygwin bash terminal, which usually means running `C:\cygwin64\bin\mintty -` (or using the shortcut if you allowed the installer to create one). If you're wanting to build with Visual Studio, this command must be run from an `x64 Native Tools Command Prompt` which the Visual Studio installer should have added to the Start Menu.

You then need to navigate to your clone - `cd /cygdrive/c/...`.

If you're compiling for Visual Studio, at this point it's necessary to run the following cryptic rune:

```
eval $(tools/msvs-promote-path)
```

which will adjust `PATH` so that Microsoft's linker appears first.

Now you run `configure` as for Unix, but it needs an extra parameter. For the mingw-w64 (GCC) port:

```
./configure --host=x86_64-w64-mingw32
```

or the MSVC (Visual Studio) port:

```
./configure --host=x86_64-pc-windows
```

and then

```
make -j
```

The testsuite can be run as for the Unix port (except that GNU parallel has to be installed by hand, which is temporarily left as an exercise for the reader) and `make -j runtop` works in the same way as on Linux.