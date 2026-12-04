# Corpus Atlas — Genealogía de HEX

**Atlas ID:** HEX-CORPUS-ATLAS  
**Version:** 0.1  
**Date:** 2026-12-03  
**Status:** Initial source map · partial review  
**Principle:** Preserve before interpreting.

## 1. Purpose

The Corpus Atlas reconstructs the documentary and conceptual genealogy of HEX. It identifies source materials, preserves their context, distinguishes original formulations from later readings, and records how concepts migrate, change or become formalized.

The Atlas is not a retrospective story that forces every early text into the present architecture. It is a research instrument for discovering continuities, discontinuities, parallel developments and unresolved origins.

## 2. Rules of evidence

1. **No origin by resemblance.** Similar wording or themes do not prove that one text derives from another.
2. **Source before interpretation.** Record the exact source, location and wording before proposing a conceptual relationship.
3. **Preserve variants.** Different versions, spellings and formulations remain visible.
4. **Date carefully.** Distinguish document creation date, upload date, modification date and inferred composition date.
5. **Separate authorship from provenance.** Do not infer authorship from a file name, account or repository location.
6. **No retroactive validation.** Later formalization does not make an earlier intuition an established theory.
7. **Respect ethical boundaries.** Private, personal or third-party material must not be published without appropriate permission and review.
8. **Record uncertainty.** Use unknown, approximate or disputed rather than inventing missing metadata.

## 3. Classification vocabulary

Every passage or item selected for the Atlas receives one or more labels:

| Label | Meaning |
|---|---|
| SOURCE | Direct wording or artifact from an identified source |
| OBSERVATION | Recorded experience or event; not automatically an independently verified fact |
| INTERPRETATION | Analytical reading of source material |
| PROPOSAL | A later formulation or design proposal |
| PHILOSOPHICAL | Claim examined primarily through conceptual argument |
| NORMATIVE | Ethical or design commitment |
| HYPOTHESIS | Bounded proposition open to specified evaluation |
| FORMALIZATION | Explicit logical, mathematical or computational representation |
| IMPLEMENTATION | Technical artifact or executable structure |
| RESULT | Outcome from a documented procedure |
| UNKNOWN | Provenance, meaning or status not yet established |

These labels classify the status of material, not its importance or quality.

## 4. Source families — initial map

### A. Creative and philosophical manuscript

**Source:** *Secrets of Real Life*  
**Current evidence inspected:** passages around printed pages 20–28 in a 40-page PDF held in the Library. Multiple file copies are present; canonical-file selection and checksum comparison remain pending.

**Observed themes in inspected passages:**
- The limits of interpreting another person and the need to preserve their partially unknown interiority.
- Different participants may hold non-equivalent maps of the same relationship without either experience being automatically false.
- Reciprocity is distinguished from symmetry.
- Writing and interpretation are described as operations that can introduce distinctions and modify the conditions of perception and action.
- A sequence appears in the text: field, intuition, form, text, reading, perception, action, new field.

**Initial classification:** SOURCE; philosophical and creative material.  
**Possible research relevance:** situated perception, interpretation, mediation, difference, autonomy, relationality and the ethical limits of observation.

**Caution:** These passages may inform later questions and principles. They do not by themselves establish a scientific theory of cognition, consciousness or social relations.

### B. Collected Channels archive

**Source:** *Collected_Channels_cleaned.docx* and duplicate/versioned copies.  
**Archive metadata shown in the document:** 32 channels and 1,158 blocks. The channel index includes names such as Hex, Insight, Stons, Seed, Sediment, Voyd, Zum, Enablements and Engine Dive.

**Observed character:** heterogeneous archive of creative notes, philosophical explorations, fragments, links, technical proposals and later research-oriented material.

**Initial classification:** SOURCE; mixed content types, to be classified item by item.

**Research relevance:** early vocabulary, recurring images and questions, emergence of project identity, transitions between creative exploration and technical proposals.

**Caution:** The archive contains materials from different stages and genres. Its cleaning and compilation process must be documented. The order of blocks in the cleaned document must not be assumed to be the original chronology without checking source metadata.

### C. Dínamo-REL and early FLUX materials

**Known repository family:** `000-FLUX/01-EXTRACTS/01-ONTO/`, `000-FLUX/00-KEY/` and related vocabulary / roadmap files.

**Candidate concepts located in earlier repository review:** composition, relation, difference, distinction, count, inscription, transformation, trajectory, coherence, threshold, resonance, dissonance, Permoativ and Delux.

**Initial classification:** SOURCE plus interpretations and proposals depending on the individual file.

**Research relevance:** transition from exploratory ontology toward a relational and operational vocabulary.

**Caution:** Do not assume all terms originated together or have stable definitions. Some vocabulary files and ontology stubs may be incomplete. Each concept needs its own source record and formulation history.

### D. Technical architecture and runtime artifacts

**Known repository families:** `000-RUN/`, `000-LIVE/`, `Src/`, Binder materials and `arena.ipynb`.

**Initial classification:** IMPLEMENTATION or PROPOSAL depending on whether an artifact is executable, tested or only described.

**Research relevance:** the transition from conceptual representation to executable operations, runtime states, observable traces and testing.

**Caution:** A directory, notebook or architecture diagram does not demonstrate a functioning or validated system. Inspect implementation, dependencies, execution history and tests separately.

### E. Research framework and governance documents

**Known repository family:** `FOUNDATIONS/`, `RESEARCH/`, `EVOLUTION/`, `concepts/`, `decisions/`, `foundations/`, `hypotheses/`, `experiments/`, `questions/`.

**Initial classification:** PROPOSAL, NORMATIVE, FORMALIZATION or governance decision depending on the document.

**Research relevance:** explicit research scope, ethical commitments, traceability and methods.

**Caution:** These documents are later organizational layers. They must not be represented as original source material.

## 5. Preliminary thematic threads

These are candidate threads for source-by-source investigation, not claims of a proven linear evolution.

| Thread | Earlier material to inspect | Later formulation to compare |
|---|---|---|
| Difference and relation | Collected Channels fragments and early relational notes | FLUX: Difference, Relation, Distinction, Count |
| Perception and interpretation | *Secrets of Real Life*, manuscript passages | Interfaces, LIVE, research on situated perception |
| Memory and inscription | archive practices, writing, records, persistence | Inscription, trajectory, memory research line |
| Identity and continuity | early reflections on self, pattern and change | Konstant(e), trajectory, coherence |
| Transformation | void, regeneration, threshold, reconfiguration | FLUX transformation sequence and computational models |
| Coordination and autonomy | relational ethics and collective language | distributed agency and HEX ethical commitment |
| Representation and execution | text, diagrams, symbolic systems | Sequences, RUN, Src, LIVE and Binder |

For each thread, the Atlas must document both supporting passages and counterexamples or discontinuities.

## 6. Source-to-concept workflow

`Source → Passage → Classification → Interpretation → Concept record → Question / Hypothesis → Formalization → Experiment → Result`

Not every source passage must become a concept. Not every concept must become a hypothesis. The path may stop, branch or return to earlier stages.

## 7. Record template

For every selected passage or artifact:

- **Passage ID:** e.g. `PASS-0001`
- **Source ID:** `SRC-XXXX`
- **Exact location:** page, channel, block, file path, heading or line range
- **Exact wording / artifact description**
- **Date and date confidence**
- **Classification labels**
- **Context immediately before and after**
- **Initial interpretation** — clearly marked as interpretation
- **Related concepts / questions**
- **Ethical or rights restrictions**
- **Uncertainties / competing readings**
- **Reviewer and review date**

## 8. Work plan

1. Identify canonical source files and compare duplicates using hashes and metadata.
2. Inventory original channels, blocks, source links and available dates for Collected Channels.
3. Inventory manuscript versions and preserve page-level references.
4. Inventory Dínamo-REL / FLUX source files in Git, including file history where available.
5. Inventory runtime and technical artifacts without assuming they are implemented.
6. Create passage records for high-value conceptual transitions.
7. Build a timeline only where dates are evidenced.
8. Compare themes and concepts while preserving discontinuities.
9. Publish an initial genealogy with explicit confidence levels and open questions.

## 9. Current limitations

- This is an initial map based on selected Library search excerpts and earlier repository inspection, not an exhaustive reading of the full corpus.
- Duplicate file copies have been surfaced; canonical versions have not yet been determined.
- The chronology of Collected Channels has not been reconstructed from original Are.na metadata.
- Every Dínamo-REL / FLUX term has not yet been checked against its earliest source.
- The implementation state of every RUN / LIVE / Src artifact has not been re-executed.
- No complete historical timeline or definitive origin claim is made here.

## 10. Governing principle

**The Atlas must preserve the difference between what was written, what was meant, what was later inferred, what was formalized and what has actually been tested.**
