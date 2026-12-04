# HEX — Concept Register

**Status:** Initial register · v0.2  
**Purpose:** Track concepts without freezing their meanings or inventing origins.

## 1. Record structure

Each concept entry should capture:

- **Identifier:** stable ID, e.g. `CON-0001`.
- **Term:** current display form and variants.
- **Origin:** earliest known source, with date confidence.
- **Source wording:** direct formulation or precise reference.
- **Knowledge type:** source statement, interpretation, philosophical proposition, normative commitment, hypothesis, model or result.
- **Maturity:** exploratory, proposed, formalized, operationalized, under_test, supported, challenged, revised or deprecated.
- **Operationalization:** not_started, partial, defined, tested or not_applicable, with explanation.
- **Current formulation:** provisional working definition.
- **Relations:** related and contrasting concepts.
- **Changes:** links to decisions and prior formulations.
- **Open questions:** unresolved issues.

## 2. Initial concept families

The repository already contains terms and working vocabularies in Λ and FLUX. The following are navigation leads, not completed definitions:

| Family | Terms / source locations | Initial note |
|---|---|---|
| Foundational assumptions | Λ, Λ-Axioms, Λ Intuitions | Review source wording and status before describing as axioms |
| Ethics and agency | Λ/Λ Ethics | Preserve original ethical texts and distinguish normative proposals |
| Relations and composition | Field, Relation, Composition, Difference, Distinction | Terms appear in FLUX vocabulary and ontology extracts |
| Dynamics | Transformation, Trajectory, Perturbation, State | Compare conceptual and computational uses |
| Representation | Inscription, Model, Register, Lens | Examine how representation and observation are defined |
| Patterns and operators | FLUX Potential-Patterns and 5-Operators | Many entries are exploratory or incomplete |
| Historical and creative vocabulary | Λ/Λ Dirts, Λ/Λ Intuitions, historical notes | Preserve context; do not normalize spelling or terminology without a record |

## 3. Seed entries for investigation

These are index stubs, not authoritative definitions:

### Field
- **Known repository locations:** `000-FLUX/00-KEY/3-Vocabulary/Field.md`; `000-FLUX/01-EXTRACTS/01-ONTO/1-Field/`
- **Status:** Existing term; full source comparison pending.
- **Questions:** Are philosophical, perceptual and computational uses equivalent or distinct?

### Relation
- **Known repository location:** `000-FLUX/00-KEY/3-Vocabulary/Relation.md`
- **Status:** Existing term; full source comparison pending.
- **Questions:** What entities, states or contexts does the relation connect?

### Transformation
- **Known repository locations:** `000-FLUX/00-KEY/3-Vocabulary/Transformation.md`; `000-FLUX/01-EXTRACTS/01-ONTO/7-Transformation/`
- **Status:** Existing term; full source comparison pending.
- **Questions:** What changes, what remains invariant, and how is the transition represented?

### Inscription
- **Known repository location:** `000-FLUX/00-KEY/3-Vocabulary/Inscription.md`
- **Status:** Existing term; full source comparison pending.
- **Questions:** How does a trace or record affect later interpretation and operation?

### Agency
- **Known repository location:** `000-FLUX/00-KEY/3-Vocabulary/Agency.md`
- **Status:** Existing term; full source comparison pending.
- **Questions:** How is agency attributed across people, tools and systems?

## 4. Provenance and interpretation labels

- **SOURCE:** wording directly present in an identified source.
- **INTERPRETATION:** analytical reading of that source.
- **PROPOSAL:** new formulation introduced by later work.
- **HYPOTHESIS:** proposition requiring investigation.
- **FORMALIZATION:** explicit formal or computational definition.
- **RESULT:** outcome produced by a documented method.

A concept may have several entries or formulations over time. Do not collapse them into a single timeless definition.

## 5. Canonical record

The new [concepts/ register](../concepts/README.md) defines the required metadata and maturity vocabulary under [ADR-0001](../decisions/ADR-0001-git-as-canonical-traceability.md). This historical register remains available during the transition.

## 6. Next step

Populate concept records only after inspecting relevant source files and corpus records. Record uncertainty rather than guessing an origin or date.
