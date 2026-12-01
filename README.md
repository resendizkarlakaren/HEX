# HEX

**Experimental framework for formalizing, modeling, and executing transformations.** HEX is an experimental environment for developing a formal system in which distinctions, relations, transformations, and their observable traces can be represented, manipulated, tested, and eventually executed.

## ❦ Early development / _experimental runtime_

HEX is currently in an exploratory stage. Conceptual clarity takes precedence over implementation volume.

## ❦ What is HEX?

HEX is an attempt to build a system capable of moving between:

**Concepts ➜ Representation ➜ Operation ➜ Traceability ➜ Model ➜ Evidence**

The objective is not merely to create another programming language or simulation framework. HEX explores whether a minimal formal vocabulary can describe **how configurations become different configurations** while remaining:

➜ representable  
➜ composable  
➜ executable  
➜ observable  
➜ testable  
➜ comparable

## ❦ Branch Structure & Workflow

HEX is organized into multiple branches, each representing a distinct experimental channel:

**HEX** 𖣂 Reference nucleus / consolidated work.

**RUN** ➜ Laboratory of performative execution.  
**LIVE** ➜ Laboratory of real-time interaction.  
**FLUX** ➜ Laboratory of dynamic change.

**Workflow:**

```text
𖣂 HEX
ᛝ ➜ 000-LIVE
ᛝ ➜ 03-Runtime Binder
ᛝ ➜ arena.ipynb
```

**Branch:** `HEX`  
**Runtime path:** `000-LIVE/03-Runtime Binder/arena.ipynb`

This modular branching structure allows experimentation without compromising stability. Each branch embodies a conceptual role, while `HEX` remains the reference point for consolidated work.

> **000-LIVE** currently contains a Binder-based experimental runtime.
>
> **Notebook:** `000-LIVE/03-Runtime Binder/arena.ipynb`  
> **Runtime:** Binder / Jupyter  
> **Purpose:** to execute, observe, and document experimental transformations in a reproducible environment.  
> **First functional checkpoint:** `binder-v0.1`

## ❦ Languages & Tools

Each branch is associated with a language or tool that reinforces its conceptual role.

**HEX** ➜ TypeScript + Markdown  
**RUN** ➜ Rust  
**LIVE** ➜ p5.js / Processing | Binder / Jupyter Notebook  
**FLUX** ➜ Go

> Note: These associations are conceptual guidelines rather than strict requirements.  
> Branches may use different languages or tools depending on the experiment.

## ❦ Development Conventions

- Commits must be descriptive and traceable.
- Merges into `HEX` require prior validation through testing.
- Experimental branches should be periodically synchronized to avoid divergence.
- Documentation accompanies code to preserve conceptual clarity.

## ❦ Architecture

```text
                 𒄆 HEX 𒄆
                      ꫂ᭪
            ┌───────────────────┐
            │                   │
            ‎ꫂ᭪݁                   ‎ꫂ᭪݁
            Λ                  FLUX
        foundations       concepts / patterns
                              │
                              ꫂ᭪
                         Sequences
                              │
                              ꫂ᭪
                             RUN
                          execution
                              │
                              ꫂ᭪
                             Src
                              │
                              ꫂ᭪
                            LIVE
                         perception
                              │
                              │
      ᡕᠵデᡁ᠊╾━ EXPERIMENTAL LAYER ━╾━ᡕᠵデᡁ᠊
                              │
                              ꫂ᭪
                    Experimental Runtime
                              │
                              ╰┈➤
                           Binder
                              │
                              ╰┈➤
                        arena.ipynb
```

## ❦ Design Philosophy

**The minimum criterion of the system is its capacity for simplification.**

A useful formalism should allow a phenomenon to be represented with fewer arbitrary assumptions while preserving the distinctions necessary for its transformation.

## ❦ Visual Identity

HEX uses a recurring visual grammar to support recognition and navigation across its documentation. The current conventions are recorded in [`HEX_VISUAL_IDENTITY.md`](HEX_VISUAL_IDENTITY.md).

❦ marks section identity.  
➜ marks direction, transition, and sequence.  
𖣂 identifies the HEX reference nucleus.  
Λ identifies the foundations layer.

The visual language is intentionally restrained: symbols carry meaning and are not used as arbitrary decoration.

## ❦ Licensing & Rights

HEX uses differentiated licensing. Do not assume that every file in this repository has the same license.

- **Software expressly designated as open:** Apache License 2.0 — see [`LICENSE-APACHE`](LICENSE-APACHE).
- **Original research and documentation expressly designated as open:** CC BY 4.0 — see [`LICENSE-DOCUMENTATION.md`](LICENSE-DOCUMENTATION.md).
- **Creative works, mixed-format notebooks, diagrams, third-party material, and reserved deliverables:** check their individual notices or agreements.
- **HEX name, marks, logos, and institutional identity:** reserved; no trademark license is granted by the software or documentation licenses.

See [`LICENSING.md`](LICENSING.md) for the scope map and [`CONTRIBUTING.md`](CONTRIBUTING.md) for open and agreement-based contribution pathways. Software contributions require DCO 1.1 sign-off (`git commit -s`). For research and documentation contributions, submit an explicit rights-and-license confirmation with the pull request.

Apache-2.0 and CC BY 4.0 permit commercial reuse of the materials they cover, subject to their respective terms. Reserved materials may be governed by separate written agreements. Rights remain with their respective holders; contributions are not automatically assigned to HEX or its maintainer.

## ❦ Possible Development Stages

- Phase I — Conceptualization
- Phase II — Formalization
- Phase III — Minimal Runtime
- Phase IV — Composition
- Phase V — Simulation
- Phase VI — Validation
- Phase VII — Expansion

## ❦ Current Priority

The immediate priority is **not to maximize functionality**, but to determine whether the conceptual core can be reduced to a sufficiently small set of coherent operations.

## ❦ Project Status

**Experimental. Conceptual architecture and runtime in development.**

ᛝ **HEX begins.** ᡕᠵデᡁ᠊╾━ **WELKUM** 𒄆

---


---

**Documentation notice:** Original text in this README is licensed under [CC BY 4.0](LICENSE-DOCUMENTATION.md), excluding HEX names, marks, visual identity, diagrams, creative assets, third-party material, and any content separately identified. Software has separate licensing terms.
