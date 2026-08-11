---
title: "Lenguaje de programación Rust: Guía de arquitectura y desarrollador"
description: "Una mirada en profundidad a la arquitectura, los entresijos y el proceso de compilación del compilador del lenguaje Rust y su biblioteca estándar, el lenguaje de programación de sistemas de código abierto."
created: 2026-08-11
tags:
  - rust
  - systems-programming
  - compiler
  - architecture
  - open-source
status: stable
---

# Lenguaje de programación Rust: Guía de arquitectura y desarrollador

## Resumen

Rust es un lenguaje de programación de sistemas de propósito general que hace hincapié en la seguridad de memoria, el rendimiento y la concurrencia sin miedo. A diferencia de C/C++, Rust garantiza la seguridad de memoria en tiempo de compilación mediante sus reglas de propiedad y préstamo, sin necesidad de un recolector de basura. El lenguaje está diseñado para crear software fiable y eficiente para una amplia gama de destinos, desde microcontroladores integrados hasta servidores web y módulos WebAssembly.

La implementación principal de código abierto es el repositorio [`rust-lang/rust`](https://github.com/rust-lang/rust), que contiene el compilador (`rustc`), la biblioteca estándar y un conjunto de herramientas (Cargo, Clippy, rustfmt, etc.). El desarrollo está gestionado por la Rust Foundation y una comunidad global mediante RFC y un sistema estructurado de equipos.

## Pila tecnológica

Rust es famoso por ser autohospedado: el compilador está escrito en Rust, con una pequeña cantidad de C/C++ para el arranque inicial y la integración de bajo nivel.

| Componente | Tecnología |
|-----------|------------|
| Front-end del compilador | Rust (`rustc`) |
| Middle-end del compilador | Rust (HIR, MIR, sistema de consultas) |
| Back-end del compilador | LLVM (predeterminado), Cranelift (opcional), C/C++ para intrínsecos de plataforma |
| Biblioteca estándar | Rust (con shims de C para la interacción con el sistema operativo) |
| Sistema de compilación | Python personalizado + Make (arranca con Cargo y rustc) |
| Gestor de paquetes | Cargo (también escrito en Rust) |
| Herramientas de documentación | rustdoc (escrito en Rust) |
| Herramientas del repositorio | Git, GitHub Actions, comprobaciones tidy |

Debido a que el compilador está escrito en Rust, se beneficia de las mismas garantías de seguridad que ofrece a los usuarios. Utiliza un modelo de arranque por etapas, donde un `rustc` estable más antiguo compila el código fuente actual para producir un compilador más nuevo.

## Estructura del repositorio

El repositorio `rust-lang/rust` es grande pero está organizado en algunos directorios clave de nivel superior:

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

El directorio `compiler/` es un espacio de trabajo de Cargo, lo que permite compilar `rustc` con las mismas herramientas que los proyectos Rust normales.

## Cómo funciona internamente

### Arranque inicial

Debido a que Rust necesita un compilador funcional para compilarse a sí mismo, el proceso de compilación utiliza una cadena de arranque:

1. Se descarga un compilador "stage 0" preconstruido (un Rust estable reciente) mediante `rustup`.
2. El stage 0 compila el código fuente de `compiler/` en un compilador "stage 1".
3. El stage 1 se utiliza para compilar la biblioteca estándar y a sí mismo de nuevo, produciendo "stage 2".
4. El stage 2 es el compilador final optimizado utilizado para los artefactos de lanzamiento.

Este proceso está orquestado por `src/bootstrap/`, que es un script de Python que invoca a Cargo con el entorno y las banderas adecuados.

### Pipeline de compilación

`rustc` transforma el código fuente a través de varias representaciones intermedias:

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

- **AST**: producido por el analizador sintáctico, utilizado por las macros y el análisis a nivel de sintaxis.
- **HIR**: desugared y anotado semánticamente; admite el emparejamiento de patrones y la información de tiempos de vida.
- **MIR**: un grafo de flujo de control simplificado con préstamos y movimientos explícitos; aquí es donde se realizan la comprobación de préstamos y muchas optimizaciones.
- **LLVM IR**: generado por el back-end, que luego LLVM optimiza y convierte en código nativo.

### El comprobador de préstamos

El comprobador de préstamos (`rustc_borrowck`) verifica que las referencias no sobrevivan a los datos a los que apuntan y que no haya dos referencias en conflicto. Opera sobre MIR mediante un análisis de flujo de datos. Las reglas clave son:

- Cada valor tiene un único propietario.
- Las referencias son compartidas (`&T`) o mutables (`&mut T`), pero nunca ambas al mismo tiempo.
- Las referencias deben seguir las restricciones de tiempo de vida.

Este diseño elimina el uso después de liberar (use-after-free), los punteros colgantes y las carreras de datos en tiempo de compilación.

### El sistema de consultas

El `rustc` moderno utiliza una arquitectura **basada en consultas**. Las tareas de compilación (por ejemplo, "verificar los tipos de esta función") se estructuran como consultas que se almacenan en caché y se paralelizan.

```rust
// Simplified view of a rustc query
fn type_of(tcx: TyCtxt<'_>, def_id: DefId) -> Ty<'tcx> {
    // Compute the type of a given item
    tcx.alloc_type(...)
}
```

Las consultas forman un grafo de dependencias: cuando una entrada cambia, el compilador puede recalcular de forma incremental solo las partes afectadas. Esto es lo que hace posible la compilación incremental.

### Optimizaciones y generación de código

El back-end predeterminado utiliza **LLVM**. `rustc_codegen_llvm` convierte MIR en LLVM IR y luego permite que LLVM realice sus propios pases de optimización (inline, vectorización, etc.). Hay un back-end alternativo, `rustc_codegen_cranelift`, disponible para compilaciones de depuración más rápidas. También hay un back-end basado en GCC (`rustc_codegen_gcc`) en desarrollo activo.

La razón de diseño detrás de esta división es reutilizar una infraestructura de optimización probada y mantener el front-end y el middle-end desarrollados de forma independiente en Rust.

## Guía de configuración

### Requisitos previos

Para compilar Rust desde el código fuente, necesitas:

- Un toolchain de Rust (recomendado: el último estable de `rustup`)
- Python 3
- Git
- Un compilador y enlazador de C++ (clang o GCC)
- CMake (para LLVM)
- curl, make y las herramientas de compilación estándar

En Ubuntu/Debian:

```bash
sudo apt install build-essential cmake python3 git curl
curl --proto '=https' --tlsv1.2 https://sh.rustup.rs -sSf | sh
```

### Clonación y compilación

```bash
git clone https://github.com/rust-lang/rust.git
cd rust
./x.py setup         # configure the build
./x.py build         # build a stage 2 compiler
```

`x.py` es el controlador de compilación (un envoltorio de Python alrededor del sistema de arranque). En Windows, usa `x.py` mediante el script `x.ps1` de PowerShell.

Para usar el toolchain compilado localmente:

```bash
rustup toolchain link local build/<host-triple>/stage2
cargo +local build --release
```

### Pruebas

```bash
./x.py test          # run the whole test suite
./x.py test tests/ui # run UI tests
```

Los contribuyentes deben ejecutar `./x.py fmt` y `./x.py tidy` antes de enviar cambios.

## Aspectos clave del código

### Propiedad y préstamo en acción

La característica central del lenguaje se demuestra con una simple transferencia de propiedad:

```rust
fn main() {
    let s = String::from("hello");
    let t = s;                 // s is moved into t
    // println!("{s}");        // error: value used after move
    println!("{t}");
}
```

El préstamo permite el acceso de solo lectura sin mover:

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

### Abstracciones de costo cero con traits

Los traits permiten código genérico que se compila en el mismo código máquina que las implementaciones específicas escritas a mano:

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

Gracias a la monomorfización, `print_it::<Article>` crea una función especializada sin sobrecarga de despacho virtual.

### Emparejamiento de patrones y `Result`

El manejo de errores sin excepciones se basa en tipos algebraicos:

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

El operador `?` es azúcar sintáctico para `match` que retorna tempranamente en caso de `Err`.

### Ejemplo de FFI inseguro

Al interactuar con C, `unsafe` aísla las operaciones peligrosas:

```rust
extern "C" {
    fn abs(input: i32) -> i32;
}

fn main() {
    let x = unsafe { abs(-42) };
    println!("{}", x); // 42
}
```

## Justificación de diseño y alternativas

El objetivo principal de diseño de Rust es la **seguridad de memoria sin recolección de basura**. Esto lo distingue de:

- **C/C++**: Rust previene el uso después de liberar y las carreras de datos en tiempo de compilación, ofreciendo un rendimiento comparable y abstracciones de costo cero. C no ofrece tales garantías; C++ solo las aborda parcialmente.
- **Go**: Go tiene un recolector de basura, concurrencia más simple y compilaciones más rápidas, pero no se puede utilizar para sistemas de metal desnudo o de tiempo real donde los tiempos de pausa deterministas son importantes.
- **Java/C#**: Ambos dependen de un recolector de basura y máquinas virtuales; Rust no tiene runtime y compila a código nativo.

El modelo de propiedad de Rust está inspirado en los tipos lineales de lenguajes académicos como Haskell y Cyclone, pero fue el primer lenguaje convencional en hacer el modelo lo suficientemente ergonómico para el uso cotidiano.

## Ecosistema y comunidad

- **Cargo** es el gestor de paquetes y orquestador de compilación predeterminado, que gestiona dependencias, pruebas y publicación en crates.io.
- **Clippy** proporciona análisis estático (linting), **rustfmt** formatea código y **rustdoc** genera documentación de API.
- El **Embedded Working Group** se dirige a microcontroladores de metal desnudo con el subconjunto `no_std`.
- El soporte de **WebAssembly** mediante `wasm32-unknown-unknown` es de primera clase, lo que convierte a Rust en una opción popular para navegadores y runtimes de borde.

El proyecto utiliza un **proceso de RFC** para cambios significativos, un modelo de gobernanza basado en equipos, y publica una nueva versión estable cada seis semanas. Cada versión es compatible con la anterior dentro de una edición, lanzándose una nueva edición aproximadamente cada tres años (2015, 2018, 2021 y la próxima edición planificada).

## Referencias

- Repositorio oficial: <https://github.com/rust-lang/rust>
- El Libro de Rust: <https://doc.rust-lang.org/book/>
- Guía de desarrollo de rustc: <https://rustc-dev-guide.rust-lang.org/>
- Documentación de Cargo: <https://doc.rust-lang.org/cargo/>
- Foro de Rust: <https://users.rust-lang.org/>