# HEX — Decision Log

**Status:** Initial log · v0.1  
**Purpose:** Record decisions that shape the project's architecture, methods and public presentation.

A decision entry should include date, status, context, decision, alternatives, rationale, consequences and links to affected materials. Superseded decisions remain in the log.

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

---

## Change protocol

To revise a decision:
1. Do not erase the prior entry.
2. Add a new decision that references the earlier ID.
3. Explain the reason and practical consequences.
4. Update affected documents with links to the new decision.
