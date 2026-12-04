# HEX — Architecture Map

**Status:** Working architecture map · v0.1  
**Purpose:** Make the current research and runtime architecture legible and reproducible.

## 1. Overview

HEX is the research program. Its environments have different responsibilities and should not be treated as interchangeable modules or as a universally linear pipeline.

```text
                         𒄆 HEX 𒄆
                              ↓
                ┌─────────────────────────┐
                │                         │
                Λ                        FLUX
          foundations              concepts / patterns
                │                         │
                └────────────┬────────────┘
                             ↓
                         Sequences
                       transitions
                             ↓
                            RUN
                         execution
                             ↓
                            Src
                      implementation
                             ↓
                           LIVE
                        perception
                             │
                             │
      ᡕᠵデᡁ᠊╾━ EXPERIMENTAL LAYER ━╾━ᡕᠵデᡁ᠊
                             ↓
                  Experimental Runtime
                             ↓
                           Binder
                             ↓
                         arena.ipynb
```

**Connector convention:** `↓` means a readable directional link; `│`, `├` and `└` express structural continuity and branching. These are text characters, not images or custom-font controls. Keep the diagram in a fenced Markdown code block.

## 2. Component boundaries

| Component | Responsibility | Does not automatically mean |
|---|---|---|
| HEX | Research program and governance | A finished theory |
| Λ | Source archive, assumptions, ethics and provenance | Empirical validation |
| FLUX | Concepts, relations, patterns and candidate principles | A proven universal law |
| Sequences | Description of transitions and processes | A fixed linear sequence |
| RUN | Execution, simulation, testing and recording | Proof that a model matches nature |
| Src | Code, tools, technical implementation and reproducibility | Conceptual validity |
| LIVE | Perceptible presentation of runtime states and events | Independent interpretation or meaning |
| Interfaces | Mediation between agents, representations and operations | Neutrality or absence of power effects |
| Experimental Runtime | Context in which selected artifacts are executed | A validated experimental platform by default |
| Binder | Translation / binding between external occurrences and internal states | Lossless or semantically neutral translation |

## 3. Interfaces as a cross-cutting layer

Interfaces are not placed at the end of the sequence. They mediate access, perception, interpretation, communication and intervention across the architecture. Their design must be examined for legibility, accessibility, consent, agency, power and reversibility.

## 4. Current repository mapping

The current repository includes:
- `Λ/` — foundational archive.
- `000-FLUX/` — conceptual vocabulary, extracts, patterns and candidate principles.
- `000-RUN/` — execution and testing materials.
- `000-LIVE/` — perceptive/runtime materials, including `000-LIVE/03-Runtime Binder/arena.ipynb`.
- `Src` — implementation materials in the existing repository structure.

The diagram is an explanatory map, not authorization to move, rename or delete existing paths. The existing directory structure remains intact during this documentation phase.

## 5. Research and runtime cycle

A practical research cycle may move recursively:

`Λ / sources → concepts and questions → formalization → protocol → RUN / execution → LIVE / observation → analysis → revision`

Feedback may return to any earlier stage. Not every research question requires every component.

## 6. Inspectability and ethical constraints

- Each visible state or result should link to its origin where technically possible.
- Preserve source context and uncertainty.
- Distinguish raw observations, transformations, interpretations and rendered views.
- Document interface assumptions and who can act, refuse, inspect or revise.
- Do not expose private source material or personal data without appropriate authorization.
- Preserve failures and negative results where they inform a research decision.

## 7. Status

This map describes intended roles inferred from current repository materials. It does not claim that every layer is fully implemented, integrated, tested or validated.
