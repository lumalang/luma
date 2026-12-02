<p align="center">
  <img src=".github/luma.png" alt="Luma" width="96" height="96">
</p>

<h1 align="center">Luma</h1>

<p align="center">
  <b>Friendly to machines, beautiful for people.</b><br>
  A small, clear programming language with its own compiler.
</p>

<p align="center">
  <a href="https://luma-lang.com/">Website</a> ·
  <a href="https://luma-lang.com/docs/">Documentation</a> ·
  <a href="https://luma-lang.com/downloads/">Downloads</a> ·
  <a href="https://github.com/lumalang/awesome-luma">Awesome Luma</a> ·
  <a href="https://github.com/lumalang/luma/issues">Issues</a>
</p>

---

```luma
obj Task {
    title: str
    done: bool = false
}

tasks: [Task] = [Task { title: "Write Luma" }, Task { title: "Ship it", done: true }]

tasks.walk(t) {
    if t.done {
        print("[x] ${t.title}")
    } else {
        print("[ ] ${t.title}")
    }
}

scores: [int] = [72, 95, 58, 88]
print("passed: ${scores.filter(fn(s) => s >= 60)}")
```

```text
$ luma run tasks.luma
[ ] Write Luma
[x] Ship it
passed: [72, 95, 88]
```

## What Luma is

- **Interpreted and compiled.** `luma run` starts a program at once, like Python.
  `luma build` turns the same file into a small native program, like Go, with
  no runtime to install. Both give the same results.
- **Its own compiler.** From source to x86-64 machine code, with no C compiler,
  linker or Go toolchain needed.
- **Clear by design.** One way to write each thing, `name: type` everywhere, and
  error messages that say what went wrong and where.
- **Batteries included.** Web servers and clients, JSON, HTML, dates, crypto,
  TCP, tests with `assert`, and AI: models, tools and MCP.
- **The manual inside.** `luma doc` shows the documentation for the very version
  you have installed, even offline.

## Install

On Linux:

```sh
curl -fsSL https://luma-lang.com/install.sh | sh
```

Windows and macOS: see [Downloads](https://luma-lang.com/downloads/). Then:

```sh
luma run hello.luma        # run it
luma build hello.luma      # or build a native program
luma doc                   # read the manual
```

## This repository

This is the home of Luma on GitHub:

- **[Issues](https://github.com/lumalang/luma/issues)**: report a bug, an
  error message that didn't help, a gap in the manual, or an idea for the
  language.
- **[Releases](https://github.com/lumalang/luma/releases)**: Luma's versions and
  their release notes.
- **[Awesome Luma](https://github.com/lumalang/awesome-luma)**: mods (Luma's
  libraries), the official ones and the community's. Problems with a mod go
  there.

The compiler's source code isn't published at the moment.

## Security

Please don't report security problems in public issues. See
[SECURITY.md](SECURITY.md).

## License

Luma is free to download and use, and the programs you write and build with it
are yours. The license will be announced.

---

<p align="center">Made in Estonia 🇪🇪</p>
