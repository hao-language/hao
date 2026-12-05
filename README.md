# Hao Programming Language

> **Status:** Early Work in Progress (WIP) — Currently designing the language specification and core architecture. The reference compiler (`haoc`) is not yet available for download.

**Hao** is an Ahead-of-Time (AOT) compiled, statically typed systems programming language built with zero `libc` dependencies, native completion-based async I/O, compile-time code execution (`@run`), and deterministic memory management via **ASAP Ownership** and **Context Arenas** (without a borrow checker or garbage collector).

### Explore the Repository

* **[`examples/`](./examples)** — Syntax showcase, memory management models (`ASAP Ownership`, `Context Arenas`), and compile-time metaprogramming examples.
* **[`specs/`](./specs)** — Draft language specifications, compiler pipeline architecture, and design notes.

## Hello World in Hao

```hao
package main

fn Run() {
  println("Hello, World!")
}
```

### License

Licensed under the [Apache License 2.0](./LICENSE).