---
title: "Rust 编程语言：架构与开发者指南"
description: "深入剖析 Rust 语言编译器与标准库（这款开源系统编程语言）的架构、内部实现和构建过程。"
created: 2026-08-11
tags:
  - rust
  - systems-programming
  - compiler
  - architecture
  - open-source
status: stable
---

# Rust 编程语言：架构与开发者指南

## 概述

Rust 是一门通用系统编程语言，强调内存安全、性能和无所畏惧的并发（fearless concurrency）。与 C/C++ 不同，Rust 通过其所有权和借用规则在编译时保证内存安全，无需垃圾回收器。该语言旨在为从嵌入式微控制器到 Web 服务器和 WebAssembly 模块的各种目标构建可靠、高效的软件。

主要的开源实现是 [`rust-lang/rust`](https://github.com/rust-lang/rust) 仓库，其中包含编译器（`rustc`）、标准库以及一系列工具（Cargo、Clippy、rustfmt 等）。开发工作由 Rust 基金会和全球社区通过 RFC 和结构化的团队系统进行管理。

## 技术栈

Rust 以自举（self-hosting）闻名：编译器本身使用 Rust 编写，仅有少量 C/C++ 代码用于引导（bootstrapping）和底层集成。

| 组件 | 技术 |
|-----------|------------|
| 编译器前端 | Rust（`rustc`） |
| 编译器中端 | Rust（HIR、MIR、查询系统） |
| 编译器后端 | LLVM（默认）、Cranelift（可选）、C/C++（用于平台 intrinsics） |
| 标准库 | Rust（含用于操作系统交互的 C shim） |
| 构建系统 | 自定义 Python + Make（使用 Cargo 和 rustc 引导） |
| 包管理器 | Cargo（同样使用 Rust 编写） |
| 文档工具 | rustdoc（使用 Rust 编写） |
| 仓库工具 | Git、GitHub Actions、tidy 检查 |

由于编译器使用 Rust 编写，它同样受益于其向用户提供的安全保证。它采用分阶段引导模型：较旧的稳定版 `rustc` 编译当前源码以生成更新的编译器。

## 仓库结构

`rust-lang/rust` 仓库规模庞大，但组织为几个关键的顶级目录：

```
rust/
├── compiler/          # The rustc compiler crates
│   ├── rustc/         # Compiler driver and main entry point
│   ├── rustc_ast/     # Parsing and AST definitions
│   ├── rustc_hir/     # High-level IR after lowering
│   ├── rustc_middle/  # Core data structures shared across queries
│   ├── rustc_borrowck/# Borrow checker implementation
│   ├── rustc_mir/     # MIR representation and MIR optimizations
│   ├── rustc_codegen_llvm/  # LLVM backend
│   ├── rustc_interface/     # Public APIs for driving compilation
│   └── rustc_*        # Additional crates for typeck, const eval, etc.
├── library/           # The standard library
│   ├── core/          # Platform-agnostic core primitives
│   ├── alloc/         # Heap-allocated types (Vec, Box, Rc)
│   ├── std/           # OS-level APIs, I/O, threads
│   └── proc_macro/    # Procedural macro support
├── src/
│   ├── bootstrap/     # Build bootstrap script (Python)
│   ├── tools/         # Cargo, Clippy, rustfmt, rustdoc, etc.
│   └── etc/           # Miscellaneous support files
├── tests/             # Test suite, UI tests, run-make tests
├── src/doc/           # The Rust Book and other documentation
└── Cargo.toml         # Workspace manifest for tooling crates
```

`compiler/` 目录是一个 Cargo 工作区，使得可以使用与常规 Rust 项目相同的工具来构建 `rustc`。

## 内部工作原理

### 引导（Bootstrapping）

由于 Rust 需要一个可用的编译器来编译自身，构建过程使用了一条引导链：

1. 通过 `rustup` 下载一个预构建的“stage 0”编译器（最近的稳定版 Rust）。
2. stage 0 将 `compiler/` 源码编译为“stage 1”编译器。
3. stage 1 用于再次编译标准库及自身，生成“stage 2”编译器。
4. stage 2 是最终用于发布产物的优化编译器。

该过程由 `src/bootstrap/` 编排，这是一个 Python 脚本，它以正确的环境和参数调用 Cargo。

### 编译流水线

`rustc` 通过多种中间表示（IR）转换源代码：

```
source text
   │  lex/parse
   ▼
AST (Abstract Syntax Tree)
   │  lowering
   ▼
HIR (High-level IR)
   │  type checking, trait resolution
   ▼
THIR / MIR (Mid-level IR)
   │  borrow checking, optimizations
   ▼
LLVM IR / Cranelift IR
   │  code generation
   ▼
machine code
```

- **AST**：由解析器生成，用于宏和语法级分析。
- **HIR**：经过脱糖（desugar）和语义标注；支持模式匹配和生命周期信息。
- **MIR**：带有显式借用和移动的简化控制流图；借用检查与许多优化在此完成。
- **LLVM IR**：由后端生成，随后由 LLVM 优化并降级（lower）为原生代码。

### 借用检查器

借用检查器（`rustc_borrowck`）验证引用不会比其指向的数据存活更久，且不存在两个引用冲突的情况。它基于 MIR 使用数据流分析进行工作。关键规则：

- 每个值都有一个唯一的所有者。
- 引用要么是共享的（`&T`），要么是可变的（`&mut T`），但绝不能同时存在。
- 引用必须遵循生命周期约束。

这种设计在编译时消除了释放后使用（use-after-free）、悬垂指针和数据竞争。

### 查询系统

现代 `rustc` 采用**基于查询（query-based）**的架构。编译任务（例如“对此函数进行类型检查”）被构造为可缓存和并行化的查询。

```rust
// Simplified view of a rustc query
fn type_of(tcx: TyCtxt<'_>, def_id: DefId) -> Ty<'tcx> {
    // Compute the type of a given item
    tcx.alloc_type(...)
}
```

查询构成依赖图：当输入变化时，编译器可以增量地仅重新计算受影响的部分。这正是增量编译得以实现的原因。

### 优化与代码生成

默认后端使用 **LLVM**。`rustc_codegen_llvm` 将 MIR 降级为 LLVM IR，然后由 LLVM 执行其自身的优化 pass（内联、向量化等）。另一种后端 `rustc_codegen_cranelift` 可用于更快的调试构建。此外，基于 GCC 的后端（`rustc_codegen_gcc`）正在积极开发中。

这种拆分的设计理念是复用经过实战检验的优化基础设施，同时保持前端和中端在 Rust 中独立开发。

## 环境搭建指南

### 前置要求

要从源码构建 Rust，你需要：

- 一个 Rust 工具链（推荐：`rustup` 提供的最新稳定版）
- Python 3
- Git
- C++ 编译器和链接器（clang 或 GCC）
- CMake（用于 LLVM）
- curl、make 和标准构建工具

在 Ubuntu/Debian 上：

```bash
sudo apt install build-essential cmake python3 git curl
curl --proto '=https' --tlsv1.2 https://sh.rustup.rs -sSf | sh
```

### 克隆与构建

```bash
git clone https://github.com/rust-lang/rust.git
cd rust
./x.py setup         # configure the build
./x.py build         # build a stage 2 compiler
```

`x.py` 是构建驱动程序（围绕引导系统的 Python 包装器）。在 Windows 上，可通过 `x.ps1` PowerShell 脚本使用 `x.py`。

要使用本地构建的工具链：

```bash
rustup toolchain link local build/<host-triple>/stage2
cargo +local build --release
```

### 测试

```bash
./x.py test          # run the whole test suite
./x.py test tests/ui # run UI tests
```

贡献者在提交更改前应运行 `./x.py fmt` 和 `./x.py tidy`。

## 关键代码解析

### 所有权与借用实战

核心语言特性可通过一个简单的所有权转移示例来演示：

```rust
fn main() {
    let s = String::from("hello");
    let t = s;                 // s is moved into t
    // println!("{s}");        // error: value used after move
    println!("{t}");
}
```

借用允许在不移动值的情况下进行只读访问：

```rust
fn print_length(s: &String) {
    println!("{}", s.len());   // borrowed immutably
}

fn main() {
    let s = String::from("world");
    print_length(&s);
    println!("{s}");           // still usable
}
```

### 使用 Trait 实现零成本抽象

Trait 允许泛型代码编译为与手写特定实现相同的机器代码：

```rust
trait Summarizable {
    fn summarize(&self) -> String;
}

struct Article {
    title: String,
}

impl Summarizable for Article {
    fn summarize(&self) -> String {
        format!("Article: {}", self.title)
    }
}

fn print_it<T: Summarizable>(item: T) {
    println!("{}", item.summarize());
}
```

由于单态化（monomorphization），`print_it::<Article>` 会创建一个没有虚分派开销的特化函数。

### 模式匹配与 `Result`

无需异常的错误处理依赖于代数类型：

```rust
use std::fs::File;
use std::io::Read;

fn read_file(path: &str) -> Result<String, std::io::Error> {
    let mut file = File::open(path)?; // `?` propagates the error
    let mut contents = String::new();
    file.read_to_string(&mut contents)?;
    Ok(contents)
}
```

`?` 运算符是 `match` 的语法糖，在遇到 `Err` 时提前返回。

### Unsafe FFI 示例

在与 C 交互时，`unsafe` 将危险操作隔离起来：

```rust
extern "C" {
    fn abs(input: i32) -> i32;
}

fn main() {
    let x = unsafe { abs(-42) };
    println!("{}", x); // 42
}
```

## 设计理念与替代方案

Rust 的主要设计目标是**无需垃圾回收的内存安全**。这使其区别于：

- **C/C++**：Rust 在编译时防止释放后使用和数据竞争，同时提供可比的性能和零成本抽象。C 没有此类保证；C++ 仅部分解决了这些问题。
- **Go**：Go 拥有垃圾回收器、更简单的并发模型和更快的编译速度，但无法用于需要确定性暂停时间的裸机或实时系统。
- **Java/C#**：两者都依赖 GC 和虚拟机；Rust 没有运行时，直接编译为原生代码。

Rust 的所有权模型受到 Haskell 和 Cyclone 等学术语言中线性类型（linear types）的启发，但它是第一个将该模型打磨得足够易用、适合日常开发的主流语言。

## 生态系统与社区

- **Cargo** 是默认的包管理器和构建编排器，负责处理依赖、测试以及发布到 crates.io。
- **Clippy** 提供 lint 检查，**rustfmt** 负责代码格式化，**rustdoc** 生成 API 文档。
- **嵌入式工作组（Embedded Working Group）** 面向使用 `no_std` 子集的裸机微控制器。
- 通过 `wasm32-unknown-unknown` 提供了**一等公民**级别的 WebAssembly 支持，使 Rust 成为浏览器和边缘运行时中的热门选择。

该项目对重大变更采用 **RFC 流程**，采用基于团队的治理模型，并每六周发布一个新的稳定版本。在同一 edition 内，每个版本都与前一个版本向后兼容，大约每三年发布一个新 edition（2015、2018、2021，以及下一个计划中的版本）。

## 参考资料

- 官方仓库：<https://github.com/rust-lang/rust>
- Rust Book：<https://doc.rust-lang.org/book/>
- rustc 开发指南：<https://rustc-dev-guide.rust-lang.org/>
- Cargo 文档：<https://doc.rust-lang.org/cargo/>
- Rust 论坛：<https://users.rust-lang.org/>