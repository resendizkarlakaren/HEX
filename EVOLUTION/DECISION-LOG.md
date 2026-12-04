# HEX — Decision Log

**Status:** Initial log · v0.2  
**Purpose:** Record decisions that shape the project's architecture, methods and public presentation.

A decision entry should include date, status, context, decision, alternatives, rationale, consequences and links to affected materials. Superseded decisions remain discoverable.

---

## D-001 — Preserve the existing reference branch

- **Date:** 2026-12-03
- **Status:** Accepted for this initiative
- **Context:** The public `HEX` branch contains the existing repository structure and technical artifacts.
- **Decision:** Keep `HEX` as the reference branch while developing the foundations initiative on `evolution/foundations-v0.1`.
- **Rationale:** This allows the new presentation to evolve without prematurely replacing the existing reference state.
- **Consequences:** Changes in this initiative remain reviewable and comparable before any merge.

## D-002 — Add a documentary layer before reorganizing existing environments

- **Date:** 2026-12-03
- **Status:** Accepted for this initiative
- **Context:** The repository already contains Λ, 000-FLUX, 000-LIVE and 000-RUN with established materials.
- **Decision:** Introduce `FOUNDATIONS/`, `RESEARCH/` and `EVOLUTION/` as explanatory and governance layers. Do not move or rename existing technical directories in this phase.
- **Rationale:** Explain the existing work before changing its location or identity.
- **Consequences:** The new documents must link to existing materials and identify mappings as provisional.

## D-003 — Separate source, interpretation and proposal

- **Date:** 2026-12-03
- **Status:** Accepted as a documentation rule
- **Context:** HEX combines original writing, references, exploratory vocabulary, formal work and technical experiments.
- **Decision:** Mark source statements, interpretations, proposals, hypotheses, formalizations and results distinctly where needed.
- **Rationale:** Preserve intellectual provenance and prevent later interpretations from being mistaken for original formulations.
- **Consequences:** The concept register and corpus atlas should retain source references and uncertainty.

## D-004 — Do not present exploratory work as validated science

- **Date:** 2026-12-03
- **Status:** Accepted as a research-position rule
- **Context:** The repository connects philosophical, mathematical and computational ideas.
- **Decision:** State the epistemic status, method and limitations of claims; distinguish analogy, simulation, formal consistency and empirical validation.
- **Rationale:** Maintain intellectual openness and credibility across disciplines.
- **Consequences:** Research pages and project descriptions should avoid unsupported claims.

## D-005 — Adopt Git as HEX's canonical traceability system

- **Date:** 2026-12-03
- **Status:** Accepted
- **Context:** The research framework requires traceability, transparency and reproducibility across sources, concepts, decisions, hypotheses and experiments.
- **Decision:** Adopt Git with a remote repository as the canonical system for documentary, conceptual, methodological and technical traceability. The detailed decision is [ADR-0001](../decisions/ADR-0001-git-as-canonical-traceability.md).
- **Rationale:** Preserve the path from source material and Λ foundations through interpretation, formalization, testing and revision.
- **Consequences:** Research records use stable IDs; substantive changes use structured commits; significant architectural or methodological changes use ADRs. Git does not replace specialized data storage where required.

## D-006 — Use a reproducible text connector in the architecture diagram

- **Date:** 2026-12-03
- **Status:** Accepted for the current documentation layer
- **Context:** The earlier connector glyph rendered inconsistently and could appear as an unknown-character or question-mark control.
- **Decision:** Replace the connector glyph `ꫂ᭪` with the Markdown-readable Unicode arrow `↓`. Retain line and branch characters where they render reliably.
- **Rationale:** Improve legibility, copyability and reproducibility without replacing HEX's identity marks or experimental separator.
- **Consequences:** The canonical architecture diagram is documented in [FOUNDATIONS/ARCHITECTURE.md](../FOUNDATIONS/ARCHITECTURE.md).

---

## Change protocol

To revise a decision:
1. Do not erase the prior entry.
2. Add a new decision that references the earlier ID.
3. Explain the reason and practical consequences.
4. Update affected documents with links to the new decision.
