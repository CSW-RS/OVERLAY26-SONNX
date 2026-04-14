# OVERLAY26-SONNX / Verified Computational Graph for Safety-Critical ML

This repository serves as the companion artifact for a paper submitted to the [OVERLAY'26](https://overlay.uniud.it/workshop/2026/) Workshop.

This work is a specific and concrete fork of a much broader initiative called [Safe ONNX](https://github.com/ericjenn/working-groups/tree/ericjenn-srpwg-wg1/safety-related-profile/sonnx) (SONNX), whose goal is to develop a **safe profile for Machine Learning**, based on the [ONNX](https://onnx.ai/) framework.

While the SONNX project covers the full scope of building a verified ML inference stack, this repository focuses on a well-defined computational graph and its execution semantics.

## Table of Contents

- [Repository Structure](#repository-structure)
- [Formal Specification](#formal-specification)
- [Running the Proofs](#running-the-proofs)
    - [Prerequisites](#prerequisites)
    - [Launching the Why3 IDE](#launching-the-why3-ide)

## Repository Structure

```
├── graph/                       # Computational graph specification
│   └── why3/
│       ├── entities.mlw         # Core graph entities
│       ├── utils.mlw            # Auxiliary functions
│       └── graph.mlw            # Graph structure, invariants and 
|                                  execution semantics    
│
└── operators/                   # Operator graph-level wrappers
    ├── add/add.mlw              # Add
    ├── sigmoid/sigmoid.mlw      # Sigmoid
    └── matmul/matmul.mlw        # MatMul
```

Each `.mlw` file has a corresponding subdirectory containing the Why3 proof session (`why3session.xml`).

## Formal Specification

All formal specifications are written in [Why3](https://www.why3.org/) (`.mlw` files). The formalization defines a computational graph structure inspired by the [ONNX](https://onnx.ai/) graph model, along with its execution semantics and a set of verified operator wrappers.

- `entities.mlw` — Defines the graph-level tensor type that distinguishes computed from uncomputed values, tensor nodes (holding an id and an optional tensor value), and computation nodes (representing operator applications with typed input/output arities).

- `utils.mlw` — Provides helper functions for collecting and checking tensor node ids, as well as graph-theoretic definitions: vertices, edges, inductive paths, cycle detection, and output reachability.

- `graph.mlw` — Defines the `graph` type with type invariants (unique ids, input/output consistency, acyclicity, reachability, and initialized inputs) and execution semantics. The `GraphExecution` module specifies how a computation node is executed, how the graph is updated, and provides preservation lemmas and a transitive execution relation.

- `operators/` — Each operator module (`add`, `sigmoid`, `matmul`) wraps a lower-level formal specification (from the [SAIV26-SONNX](https://github.com/criticalsoftware/SAIV26-SONNX/tree/main) project) and adapts it to the graph-level tensor types, delegating computation to the verified operator implementations.

## Running the Proofs

### Prerequisites

- [Why3](https://www.why3.org/) — version 1.8.0

- SMT solvers:
    - [Alt-Ergo](https://alt-ergo.ocamlpro.com/) — version 2.6.2
    - [CVC4](https://cvc4.github.io/getting-started.html) — version 1.8
    - [CVC5](https://cvc5.github.io/docs/latest/installation/installation.html) — version 1.2.1
    - [Z3](https://github.com/Z3Prover/z3) — version 4.13.4

This project depends on the [SAIV26-SONNX](https://github.com/criticalsoftware/SAIV26-SONNX/tree/main) project, which provides the core tensor definitions and the formal operator specifications. Ensure it is cloned and available at the expected relative path (see commands below).

Once Why3 is installed, locate your `.why3.conf` file and add `/absolute/path/to/saiv/tensor/tensor` to the `loadpath` section. Replace `/absolute/path/to/` with the actual path to the repository on your system..

### Launching the Why3 IDE

All commands assume you are in the directory of the `.mlw` file you want to open. The `-L` flag adds directories to Why3's load path.

**Entities** (from `graph/why3/`):
```bash
cd graph/why3
why3 ide entities.mlw
```

**Utilities** (from `graph/why3/`):
```bash
cd graph/why3
why3 ide -L . utils.mlw
```

**Graph** (from `graph/why3/`):
```bash
cd graph/why3
why3 ide -L ../../../../saiv/ -L . -L ../../ graph.mlw
```

**Operators** (from each operator's directory, e.g. `operators/matmul/`):
```bash
cd operators/matmul
why3 ide -L ../../../../saiv/ -L ../../graph/why3/ matmul.mlw
```

The same pattern applies to `operators/add/` and `operators/sigmoid/`.

The IDE will load the file, display all proof obligations (goals), and show the status of each previously completed proof. Proof sessions are stored in the corresponding subdirectory (e.g., `graph/why3/graph/why3session.xml`).

**Note:** When replaying proofs, you may need to increase the solver timeout. This can be configured in Why3 under *File > Preferences*. Some proofs rely on specific transformations and instantiations applied through the Why3 IDE — the required transformations are recorded in each `why3session.xml` file.