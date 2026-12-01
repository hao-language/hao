# Hao Language Specification: Overview & Architecture

* **Status:** Draft (WIP)
* **Specification Version:** 0.0.1
* **Target Domain:** High-level systems programming, network engines, browser and UI components, CLI utilities, and embeddable native libraries.

---

### 1. Philosophy & Core Goals

**Hao** is an Ahead-of-Time (AOT) compiled, statically typed programming language designed as a platform-independent specification. Its primary goal is to combine the readability and development speed of modern high-level languages with the predictable performance and hardware-level control of low-level systems languages.

**Core Principles:**
1. **Zero `libc` Dependency:** Hao does not rely on the C standard library (`libc`) or external system linkers. All OS interactions are built directly on top of kernel system calls (`syscalls` via `@asm`) or native OS system APIs (such as `ntdll.dll` / `kernel32.dll`).
2. **Backend Independence:** Hao is defined as a strict specification. The reference compiler (`haoc`) uses a custom SSA intermediate representation and a built-in linker for instant cross-compilation, while allowing alternative implementations targeting any backend (LLVM, Cranelift, QBE).
3. **Zero Hidden Runtime:** Compiled binaries contain no virtual machine, green-thread scheduler, or garbage collector (GC). Startup latency is virtually zero.
4. **Safety Without Borrow Checker:** Hao completely rejects Rust-style borrow checking and lifetime annotations (`'a`). Instead, it achieves deterministic, leak-free resource management through **ASAP Ownership** and **Context Arenas**, eliminating boilerplate and compiler friction.

---

### 2. Compiler Architecture (Build Pipeline)

Compilation of a Hao project follows a strict 4-stage pipeline:

```text
[ Source Code (.hao) + hao.toml ]
                │
                ▼
1. FRONTEND (Lexer + Parser + Type Checker)
   - Automatic Semicolon Insertion (ASI) at the lexer level.
   - AST construction and namespace resolution (`base:`, `vendor:`, `sys:`).
                │
                ▼
2. MIDDLE-END (Custom SSA + Metaprogramming)
   - Compile-time evaluation of `@run` and `@if` directives.
   - Liveness analysis and automatic destructor injection (`ASAP Ownership`).
   - Core SSA optimizations (constant folding, dead code elimination).
                │
                ▼
3. BACKEND (Machine Code Generation)
   - Translation of SSA into native machine instructions (`arm64`, `x86_64`, `wasm`).
                │
                ▼
4. LINKER (Built-in Linker)
   - Emission of standalone executables (ELF for Linux/Android, PE for Windows, Mach-O for macOS)
     or shared libraries (`.so` / `.dll`) for embedding.
```

---

### 3. Memory & Resource Management

Hao uses a hybrid, deterministic memory model without garbage collection or lifetime tracking:
* **ASAP Ownership (As Soon As Possible):** Using SSA liveness analysis, the compiler identifies the exact last read instruction of a variable and injects memory deallocation or handle closure immediately after that point, rather than waiting for the end of the lexical scope.
* **Context Arenas:** Through an implicit context (`push_context`), developers can redirect all allocations within a block into a fast linear arena (`mem.Arena`), turning individual ASAP frees into no-ops and reclaiming all memory in a single CPU cycle.
* **Deferred Execution (`defer`):** Guarantees cleanup or state reset at any exit point of a function or loop iteration.

---

### 4. Module System & Foreign Ecosystem

* **Project Configuration:** A root `hao.toml` file defines the module name, compiler version, optimization profile, and external dependencies.
* **Root Namespaces:**
  * `base:` — Hao standard library (`base:os`, `base:io`, `base:mem`, `base:strings`).
  * `sys:` — Low-level OS and architecture-specific primitives (`sys:linux`, `sys:android`, `sys:windows`).
  * `vendor:` — Curated, ready-to-use bindings for popular native libraries (`vendor:sqlite`, `vendor:lwip`, `vendor:openssl`) bundled with the toolchain.
  * `pkg:` — External third-party packages declared in `hao.toml`.
* **Headerless C FFI (`Zero C Compiler`):** Both `vendor:` packages and custom foreign imports load shared libraries (`.so` / `.dll`) dynamically at runtime via direct OS symbol resolution (`dlopen`/`dlsym` or `LoadLibrary`/`GetProcAddress`) and invoke functions directly according to the platform C ABI—requiring no C compiler, no C headers, and no `libc`.

---

### 5. Native Asynchronous I/O

Instead of heavy runtime-managed green threads, Hao provides a completion-based I/O event queue (`EventLoop` in `base:io`):
* **Linux / Android:** Direct interface over `io_uring` / `epoll` via raw syscalls.
* **Windows:** Native `IOCP`.
* **WebAssembly:** Direct integration with the host browser Event Loop.

---

### 6. Core Syntax Conventions

* **Entry Point:** A public `fn Main()` function in the root package.
* **Visibility:** All declarations are public by default; the `local` modifier restricts visibility to the current module.
* **Mutability:** `let` declares an immutable binding; `var` declares a mutable variable.
* **Error Handling:** Lightweight error unions (`!T`) handled via `try` propagation or `catch (err) { ... }` blocks.
* **Metaprogramming:** All compile-time directives are explicitly prefixed with `@` (`@import`, `@run`, `@load`, `@if`, `@asm`, `@format`).