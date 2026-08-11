---
title: "Langage de programmation Rust : architecture et guide du développeur"
description: "Un aperçu approfondi de l'architecture, des composants internes et du processus de construction du compilateur du langage Rust et de la bibliothèque standard, le langage de programmation système open source."
created: 2026-08-11
tags:
  - rust
  - systems-programming
  - compiler
  - architecture
  - open-source
status: stable
---

# Langage de programmation Rust : architecture et guide du développeur

## Aperçu

Rust est un langage de programmation système polyvalent qui met l'accent sur la sécurité mémoire, la performance et la concurrence sans peur. Contrairement à C/C++, Rust garantit la sécurité mémoire au moment de la compilation grâce à ses règles de possession et d'emprunt, sans nécessiter de ramasse-miettes. Le langage est conçu pour créer des logiciels fiables et efficaces pour une large gamme de cibles, des microcontrôleurs embarqués aux serveurs web et aux modules WebAssembly.

L'implémentation open source principale est le dépôt [`rust-lang/rust`](https://github.com/rust-lang/rust), qui contient le compilateur (`rustc`), la bibliothèque standard et une suite d'outils (Cargo, Clippy, rustfmt, etc.). Le développement est géré par la Fondation Rust et une communauté mondiale via des RFC et un système d'équipes structuré.

## Pile technologique

Rust est célèbre pour être auto-hébergé : le compilateur est écrit en Rust lui-même, avec une petite quantité de C/C++ pour l'amorçage et l'intégration de bas niveau.

| Composant | Technologie |
|-----------|------------|
| Front-end du compilateur | Rust (`rustc`) |
| Middle-end du compilateur | Rust (HIR, MIR, système de requêtes) |
| Back-end du compilateur | LLVM (par défaut), Cranelift (optionnel), C/C++ pour les intrinsèques de plateforme |
| Bibliothèque standard | Rust (avec des adaptateurs C pour l'interaction avec le système d'exploitation) |
| Système de construction | Python personnalisé + Make (amorcé avec Cargo et rustc) |
| Gestionnaire de paquets | Cargo (également écrit en Rust) |
| Outils de documentation | rustdoc (écrit en Rust) |
| Outillage de dépôt | Git, GitHub Actions, vérifications tidy |

Parce que le compilateur est écrit en Rust, il bénéficie des mêmes garanties de sécurité qu'il offre aux utilisateurs. Il utilise un modèle d'amorçage par étapes, où un `rustc` stable plus ancien compile le code source actuel pour produire un compilateur plus récent.

## Structure du dépôt

Le dépôt `rust-lang/rust` est vaste mais organisé en quelques répertoires de premier niveau clés :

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

Le répertoire `compiler/` est un espace de travail Cargo, ce qui permet de construire `rustc` avec les mêmes outils que les projets Rust classiques.

## Fonctionnement interne

### Amorçage

Comme Rust a besoin d'un compilateur fonctionnel pour se compiler lui-même, le processus de construction utilise une chaîne d'amorçage :

1. Un compilateur « stage 0 » préconstruit (un Rust stable récent) est téléchargé via `rustup`.
2. Le stage 0 compile le code source de `compiler/` en un compilateur « stage 1 ».
3. Le stage 1 est utilisé pour compiler la bibliothèque standard puis lui-même, produisant ainsi le « stage 2 ».
4. Le stage 2 est le compilateur final et optimisé utilisé pour les artefacts de publication.

Ce processus est orchestré par `src/bootstrap/`, un script Python qui invoque Cargo avec l'environnement et les indicateurs appropriés.

### Pipeline de compilation

`rustc` transforme le code source à travers plusieurs représentations intermédiaires :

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

- **AST** : produit par l'analyseur syntaxique, utilisé par les macros et l'analyse au niveau syntaxique.
- **HIR** : désucré et annoté sémantiquement ; prend en charge le filtrage par motif et les informations de durée de vie.
- **MIR** : un graphe de flux de contrôle simplifié avec des emprunts et des déplacements explicites ; c'est là que s'effectuent la vérification des emprunts et de nombreuses optimisations.
- **LLVM IR** : généré par le backend, puis optimisé et abaissé en code natif par LLVM.

### Le vérificateur d'emprunt

Le vérificateur d'emprunt (`rustc_borrowck`) vérifie que les références ne survivent pas aux données qu'elles pointent et qu'aucune paire de références n'entre en conflit. Il fonctionne sur MIR en utilisant une analyse de flux de données. Les règles clés :

- Chaque valeur a un propriétaire unique.
- Les références sont soit partagées (`&T`), soit mutables (`&mut T`), mais jamais les deux en même temps.
- Les références doivent respecter les contraintes de durée de vie.

Cette conception élimine les utilisations après libération, les pointeurs pendants et les courses de données au moment de la compilation.

### Le système de requêtes

Le `rustc` moderne utilise une architecture **basée sur les requêtes**. Les tâches de compilation (par exemple, « vérifier le type de cette fonction ») sont structurées en requêtes mises en cache et parallélisées.

```rust
// Simplified view of a rustc query
fn type_of(tcx: TyCtxt<'_>, def_id: DefId) -> Ty<'tcx> {
    // Compute the type of a given item
    tcx.alloc_type(...)
}
```

Les requêtes forment un graphe de dépendances : lorsqu'une entrée change, le compilateur peut recalculer de manière incrémentale uniquement les parties affectées. C'est ce qui rend possible la compilation incrémentale.

### Optimisations et génération de code

Le backend par défaut utilise **LLVM**. `rustc_codegen_llvm` abaisse MIR en LLVM IR, puis laisse LLVM effectuer ses propres passes d'optimisation (inlining, vectorisation, etc.). Un backend alternatif, `rustc_codegen_cranelift`, est disponible pour des builds de débogage plus rapides. Il existe également un backend basé sur GCC (`rustc_codegen_gcc`) en cours de développement actif.

La raison d'être de cette séparation est de réutiliser une infrastructure d'optimisation éprouvée tout en conservant un front-end et un middle-end développés indépendamment en Rust.

## Guide d'installation

### Prérequis

Pour compiler Rust depuis le code source, vous avez besoin de :

- Une chaîne d'outils Rust (recommandée : la dernière version stable de `rustup`)
- Python 3
- Git
- Un compilateur et un éditeur de liens C++ (clang ou GCC)
- CMake (pour LLVM)
- curl, make et les outils de construction standard

Sur Ubuntu/Debian :

```bash
sudo apt install build-essential cmake python3 git curl
curl --proto '=https' --tlsv1.2 https://sh.rustup.rs -sSf | sh
```

### Clonage et compilation

```bash
git clone https://github.com/rust-lang/rust.git
cd rust
./x.py setup         # configure the build
./x.py build         # build a stage 2 compiler
```

`x.py` est le pilote de construction (un wrapper Python autour du système d'amorçage). Sous Windows, utilisez `x.py` via le script PowerShell `x.ps1`.

Pour utiliser la chaîne d'outils compilée localement :

```bash
rustup toolchain link local build/<host-triple>/stage2
cargo +local build --release
```

### Tests

```bash
./x.py test          # run the whole test suite
./x.py test tests/ui # run UI tests
```

Les contributeurs doivent exécuter `./x.py fmt` et `./x.py tidy` avant de soumettre des modifications.

## Aperçus clés du code

### La possession et l'emprunt en action

La fonctionnalité centrale du langage est démontrée par un simple transfert de possession :

```rust
fn main() {
    let s = String::from("hello");
    let t = s;                 // s is moved into t
    // println!("{s}");        // error: value used after move
    println!("{t}");
}
```

L'emprunt permet un accès en lecture seule sans déplacement :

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

### Abstractions à coût zéro avec les traits

Les traits permettent d'écrire du code générique qui se compile en le même code machine que des implémentations spécifiques écrites à la main :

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

Grâce à la monomorphisation, `print_it::<Article>` crée une fonction spécialisée sans surcoût de dispatch virtuel.

### Filtrage par motif et `Result`

La gestion des erreurs sans exceptions repose sur les types algébriques :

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

L'opérateur `?` est un sucre syntaxique pour un `match` qui retourne prématurément en cas de `Err`.

### Exemple de FFI unsafe

Lors des interactions avec C, `unsafe` isole les opérations dangereuses :

```rust
extern "C" {
    fn abs(input: i32) -> i32;
}

fn main() {
    let x = unsafe { abs(-42) };
    println!("{}", x); // 42
}
```

## Justification de la conception et alternatives

L'objectif principal de Rust est **la sécurité mémoire sans ramasse-miettes**. Cela le distingue de :

- **C/C++** : Rust empêche les utilisations après libération et les courses de données au moment de la compilation, tout en offrant des performances comparables et des abstractions à coût zéro. C n'offre pas de telles garanties ; C++ ne les traite que partiellement.
- **Go** : Go dispose d'un ramasse-miettes, d'une concurrence plus simple et de temps de compilation plus rapides, mais ne peut pas être utilisé pour des systèmes bare-metal ou temps réel où les temps de pause déterministes sont importants.
- **Java/C#** : Les deux reposent sur un ramasse-miettes et des machines virtuelles ; Rust n'a pas d'exécution (runtime) et compile en code natif.

Le modèle de possession de Rust s'inspire des types linéaires des langages académiques tels que Haskell et Cyclone, mais il a été le premier langage grand public à rendre ce modèle suffisamment ergonomique pour un usage quotidien.

## Écosystème et communauté

- **Cargo** est le gestionnaire de paquets et l'orchestrateur de construction par défaut, gérant les dépendances, les tests et la publication sur crates.io.
- **Clippy** fournit l'analyse statique (linting), **rustfmt** formate le code et **rustdoc** génère la documentation des API.
- Le **groupe de travail embarqué (Embedded Working Group)** cible les microcontrôleurs bare-metal avec le sous-ensemble `no_std`.
- La prise en charge de **WebAssembly** via `wasm32-unknown-unknown` est de première classe, ce qui fait de Rust un choix populaire pour les exécutions (runtimes) de navigateur et de périphérie (edge).

Le projet utilise un **processus RFC** pour les changements importants, un modèle de gouvernance basé sur des équipes, et publie une nouvelle version stable toutes les six semaines. Chaque version est rétrocompatible avec la précédente au sein d'une édition, une nouvelle édition étant publiée environ tous les trois ans (2015, 2018, 2021 et la prochaine édition prévue).

## Références

- Dépôt officiel : <https://github.com/rust-lang/rust>
- Rust Book : <https://doc.rust-lang.org/book/>
- Guide du développeur rustc : <https://rustc-dev-guide.rust-lang.org/>
- Documentation de Cargo : <https://doc.rust-lang.org/cargo/>
- Forum Rust : <https://users.rust-lang.org/>