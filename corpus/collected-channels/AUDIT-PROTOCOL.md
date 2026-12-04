# Corpus Audit Protocol — Collected Channels

**Protocol ID:** HEX-CORPUS-AUDIT-001  
**Version:** 0.1  
**Date:** 2026-12-03  
**Status:** Initial operational protocol · ready for controlled application  
**Applies to:** `SRC-0002 — Collected Channels`  
**Governing principle:** Preserve before interpreting.

---

## 1. Purpose

This protocol defines a reproducible method for preserving, inventorying, examining and interpreting the Collected Channels archive as a research corpus.

The audit must make it possible for another contributor to determine:

- which source artifact was examined;
- where a passage came from;
- what transformations were applied to the artifact;
- which metadata is original, derived, inferred or unknown;
- how a classification or interpretation was produced;
- which HEX concept, question or hypothesis is connected to the passage;
- what remains uncertain, incomplete or disputed.

The protocol is designed to reconstruct documentary and conceptual genealogy without projecting the current HEX framework backwards onto earlier material.

## 2. Scope

The initial target is the archive currently described as containing **32 channels and 1,158 blocks**. These figures are provisional until independently reconciled against the source artifacts and, where accessible, the original Are.na records.

The audit covers:

1. source-file identification and preservation;
2. duplicate and version comparison;
3. structural inventory of channels and blocks;
4. provenance and metadata assessment;
5. content classification;
6. contextual reading and interpretation;
7. traceable links to HEX research records;
8. quality review and publication of an audit report.

The protocol does not assume that the cleaned DOCX is a complete or faithful representation of the original Are.na archive. It does not authorize reorganizing, deleting, editing or synchronizing the original account or source files.

## 3. Normative principles

### 3.1 Source before interpretation

Capture the source identity, location and available context before assigning meaning or connecting material to HEX.

### 3.2 No genealogy by resemblance

Thematic or lexical similarity is not proof of historical influence, derivation or conceptual continuity. A genealogical claim requires documentary evidence or must be labelled as an interpretation.

### 3.3 Preserve source distinctions

Keep original wording, spelling, punctuation, language, links, identifiers and ordering where recoverable. Do not silently correct, translate, normalize or merge source content.

### 3.4 Separate original and derived metadata

Distinguish metadata supplied by the source platform from metadata extracted from a file, added by an auditor or inferred during analysis.

### 3.5 Record uncertainty explicitly

Use `unknown`, `not available`, `not inspected`, `approximate` or `disputed` as appropriate. Never fill gaps with plausible guesses.

### 3.6 No retroactive validation

A later concept, formalization or implementation does not establish that an earlier fragment already contained that concept in its later sense.

### 3.7 Preserve plurality and contradiction

Do not force heterogeneous, inconsistent or abandoned material into one coherent narrative. Contradictions, abandoned formulations and unresolved variants are findings.

### 3.8 Minimize exposure

Personal, private, sensitive or third-party content must be reviewed before inclusion in public repository artifacts. Public availability on a platform does not automatically grant permission to reproduce content in full.

### 3.9 Reproducibility

Every material transformation and analytical decision must have enough information for another contributor to repeat or challenge it.

## 4. Evidence model

Every audit statement must be identifiable as one of the following evidence classes:

| Code | Evidence class | Meaning |
|---|---|---|
| `SRC` | Source content | Directly present in an identified source artifact |
| `META-ORIG` | Original metadata | Supplied by the originating platform or record |
| `META-FILE` | File metadata | Obtained from the inspected file or container |
| `DERIVED` | Derived data | Produced by extraction, parsing, counting or transformation |
| `OBS` | Audit observation | Directly observed by the auditor during inspection |
| `INFER` | Inference | Reasoned conclusion that goes beyond direct source wording |
| `UNKNOWN` | Unknown | Not established by available evidence |

An audit record should identify the evidence class and, where possible, the exact artifact, channel, block, page, paragraph, URL or line supporting it.

### 4.1 Provenance confidence

Use the following controlled values:

- **VERIFIED:** directly supported by an inspectable source record or reproducible comparison.
- **CORROBORATED:** supported by two or more independent records that agree.
- **PARTIAL:** some provenance fields are supported, but one or more important fields remain unavailable.
- **INFERRED:** based on indirect evidence; the inference and rationale must be stated.
- **UNKNOWN:** evidence is insufficient.
- **DISPUTED:** available sources conflict and the conflict is unresolved.

These labels describe provenance, not the truth or quality of the content.

## 5. Source preservation and file handling

### 5.1 Preservation rule

Before content analysis begins:

1. identify every available copy and variant;
2. record its exact filename, location, file size and available timestamps;
3. calculate a SHA-256 checksum over the original file bytes;
4. preserve the original files unchanged;
5. designate a working copy for extraction, without treating it as the canonical source by default.

A checksum establishes byte-level identity between files. It does not establish authorship, authenticity, creation date or historical priority.

### 5.2 Duplicate handling

Classify file relationships as:

- **BYTE-IDENTICAL:** SHA-256 hashes match.
- **CONTENT-SIMILAR:** extracted content appears similar, but file hashes differ.
- **VERSION-CANDIDATE:** differences suggest a revised or separately exported version.
- **UNRELATED:** no supported basis for treating the files as versions of one another.
- **UNRESOLVED:** comparison is incomplete.

Do not delete duplicate or superseded files during the audit. Preserve each candidate's record and explain any selection of a working copy.

### 5.3 Original and derivative artifacts

Keep original artifacts separate from derivatives such as extracted text, OCR output, normalized tables or conversion files.

Every derivative must record:

- derivative ID and filename;
- parent source artifact ID;
- tool or method used;
- date of transformation;
- operator or responsible contributor;
- settings or relevant parameters;
- known extraction limitations;
- derivative SHA-256.

A derivative is a convenience for analysis, not a replacement for its source.

### 5.4 Hash distinction

Use SHA-256 for source-file integrity. Git object hashes may also be recorded for repository traceability, but a Git blob SHA is not a substitute for the SHA-256 checksum of the original file.

## 6. Identifier system

Audit identifiers must be stable, unique and independent of the source's own identifiers.

| Entity | Audit ID pattern | Example |
|---|---|---|
| Source family | `SRC-NNNN` | `SRC-0002` |
| Source artifact | `ART-NNNN` | `ART-0001` |
| Channel | `CH-NNN` | `CH-001` |
| Block | `BLK-NNNNN` | `BLK-00001` |
| Derivative | `DER-NNNN` | `DER-0001` |
| Audit finding | `FND-NNNN` | `FND-0001` |
| Interpretation | `INT-NNNN` | `INT-0001` |

Rules:

1. Never reuse an audit ID.
2. Never overwrite an original platform ID with an audit ID.
3. Store original IDs in separate fields.
4. If an original ID is unavailable, leave it empty and assign an audit ID.
5. If the same block appears in multiple artifacts, record each occurrence and link them; do not silently collapse them into one record.
6. If a record is later found to be erroneous, mark it superseded or withdrawn and preserve the audit history.

## 7. Structural inventory

### 7.1 Channel register

Create one record for every channel encountered. At minimum, record:

- audit channel ID;
- exact original channel name;
- original channel ID or URL, if available;
- parent source artifact ID;
- source location in the derivative;
- original block count, if available;
- observed block count;
- ordering information and its origin;
- privacy or access status, if known;
- provenance confidence;
- review status;
- notes and unresolved discrepancies.

Do not alphabetize or rename the source representation in a way that destroys its original order. A separate sortable view may be generated.

### 7.2 Block register

Create one record for every block encountered. At minimum, record:

- audit block ID;
- original block ID, if available;
- channel audit ID;
- source artifact ID;
- source location (page, paragraph, row, URL or platform record);
- original sequence or position, if recoverable;
- exact captured text or a protected reference to it;
- original URL or attachment reference, if available;
- original creation and update timestamps, if available;
- extraction method;
- content completeness;
- privacy review status;
- provenance confidence;
- classification status.

For large or sensitive content, the public register may store a stable reference and a short description rather than reproducing the full text. The underlying source must remain available to authorized auditors.

### 7.3 Count reconciliation

The reported totals of 32 channels and 1,158 blocks are initial expectations, not acceptance criteria by themselves.

Reconcile at least:

- channel count in source metadata;
- channel records in the structural inventory;
- block count reported by source metadata;
- block records actually extracted;
- blocks omitted, duplicated, malformed or inaccessible;
- count differences between source artifacts and derivatives.

Every discrepancy must have a finding ID, explanation and status. Do not alter counts to force agreement.

## 8. Provenance and temporal assessment

For every date, record both its value and its type:

- original platform creation time;
- original platform update time;
- export or compilation time;
- file creation time;
- file modification time;
- Library upload time;
- Git commit time;
- inferred composition time.

Never treat these timestamps as interchangeable.

Record timezone and precision when known. If a timestamp has no timezone, mark the timezone as unknown rather than assuming local time.

Where possible, corroborate provenance against original Are.na records, source links, export metadata or other independent evidence. If original metadata cannot be recovered, retain the limitation in the report.

## 9. Content classification

Classification is descriptive and non-exclusive. A block may receive multiple labels.

| Label | Meaning |
|---|---|
| `OBSERVATION` | Recorded experience or event; not automatically independently verified |
| `QUESTION` | An explicit or clearly expressed question |
| `INTERPRETATION` | A reading or explanation of a phenomenon |
| `PROPOSAL` | A suggested action, design or possibility |
| `PHILOSOPHICAL` | Material primarily concerned with conceptual or philosophical argument |
| `NORMATIVE` | An ethical, political or design commitment |
| `HYPOTHESIS` | A bounded proposition open to specified evaluation |
| `FORMALIZATION` | An explicit logical, mathematical or computational representation |
| `IMPLEMENTATION` | A technical artifact or executable realization |
| `RESULT` | An outcome of a documented procedure |
| `CREATIVE` | Poetic, artistic, fictional or experimental expression |
| `REFERENCE` | A link, citation, external work or resource |
| `UNKNOWN` | The content type or function is not established |

For each classification, record the rationale and auditor. If interpretation is required to assign a label, mark the classification as provisional.

Do not classify a passage as a scientific result merely because it describes an experience or makes an assertive statement.

## 10. Contextual reading and interpretation

### 10.1 Context preservation

A selected passage must retain enough context to avoid changing its meaning through isolation. Depending on the source, this may include:

- preceding and following blocks;
- channel description and channel identity;
- source links and attached media;
- original sequence;
- surrounding paragraphs or page context;
- known discussion or collection context.

If context is unavailable, state that limitation.

### 10.2 Interpretation record

Each substantive interpretation must have its own record containing:

- interpretation ID;
- author or auditor;
- date;
- referenced source artifact, channel and block IDs;
- exact evidence or source location;
- interpretation statement;
- reasoning connecting evidence to interpretation;
- alternative readings considered;
- confidence and limitations;
- related HEX concepts, questions or hypotheses;
- review status.

### 10.3 Relationship types

When connecting source material to HEX, use explicit relationship labels:

- **EXPLICIT:** the source directly states the relevant formulation.
- **DOCUMENTED-INFLUENCE:** a traceable record supports historical influence or derivation.
- **CONCEPTUAL-CONTINUITY:** a reasoned continuity is supported by multiple passages or records, without claiming direct derivation.
- **ANALOGY:** a useful resemblance, not evidence of genealogy.
- **RETROSPECTIVE-INTERPRETATION:** a present-day reading of earlier material.
- **CONTRADICTION:** the source conflicts with a later or parallel formulation.
- **UNRESOLVED:** the relationship cannot yet be determined.

A relationship must never be labelled as documented influence based only on similarity.

## 11. Privacy, permissions and publication

Before a passage or attachment is copied into a public repository:

1. identify whether it contains personal, private, sensitive or third-party information;
2. check whether publication or redistribution is authorized;
3. consider whether a short quotation, summary or source reference is sufficient;
4. redact or restrict material where appropriate;
5. record the review outcome without exposing restricted content.

Do not assume that a publicly viewable Are.na block is automatically licensed for republication. Preserve attribution and respect applicable rights and platform terms.

If permission is unclear, keep the material out of public repository artifacts and record the unresolved status.

## 12. Audit workflow and stage gates

The audit proceeds through controlled stages. A stage is not complete merely because work has started.

### Stage A — Preservation and integrity

**Actions**
- enumerate available source artifacts;
- record file metadata;
- calculate SHA-256;
- compare exact duplicates;
- preserve originals;
- identify a working derivative.

**Exit criteria**
- every known artifact has an artifact record;
- checksums and file sizes are recorded;
- original files remain unchanged;
- duplicate relationships and unresolved comparisons are documented.

### Stage B — Structural inventory

**Actions**
- enumerate channels;
- enumerate blocks;
- capture original identifiers and source locations;
- reconcile counts;
- identify missing or malformed content.

**Exit criteria**
- every encountered channel and block has an audit ID;
- observed counts are reported;
- discrepancies have finding IDs;
- no missing record is silently omitted.

### Stage C — Provenance and classification

**Actions**
- assess timestamps, links and origin metadata;
- assign provenance confidence;
- classify blocks;
- document classification rationale and uncertainty.

**Exit criteria**
- provenance fields distinguish original, derived and inferred data;
- classifications are traceable to the source;
- unknown and disputed values remain explicit.

### Stage D — Contextual analysis

**Actions**
- select passages with sufficient context;
- create interpretation records;
- record alternative readings and contradictions;
- identify candidate connections to HEX.

**Exit criteria**
- each substantive interpretation cites source locations;
- relationship types are assigned;
- analogy is not presented as historical influence;
- privacy and publication review is complete for material proposed for release.

### Stage E — Review and publication

**Actions**
- perform independent or second-pass checks where possible;
- resolve or document discrepancies;
- generate an audit report;
- commit the records and report to the working branch.

**Exit criteria**
- report states scope, method, coverage, limitations and unresolved issues;
- counts can be reproduced from the registers;
- a reviewer can trace sample interpretations to source evidence;
- the published status accurately reflects the coverage achieved.

## 13. Quality assurance

Use the following review checks:

- **Identity check:** does every record point to the correct artifact, channel and block?
- **Fidelity check:** does captured text match the source, including meaningful spelling and formatting?
- **Context check:** has enough surrounding material been retained?
- **Metadata check:** are original, file-derived and inferred dates distinguished?
- **Classification check:** is the label supported by the content?
- **Interpretation check:** can another reader see how the evidence supports the reading?
- **Genealogy check:** is a claimed historical connection supported by documentary evidence?
- **Privacy check:** is the material appropriate to publish?
- **Reproducibility check:** can another contributor repeat the extraction or calculation?

For a second-pass review, record reviewer, date, sample or coverage, findings and disposition. A review is not independent if the reviewer merely copies the original classification without inspecting its evidence.

## 14. Audit status vocabulary

Use these statuses consistently:

| Status | Meaning |
|---|---|
| `NOT-STARTED` | Work has not begun |
| `IN-PROGRESS` | Work is underway |
| `PENDING-REVIEW` | Work is complete but not yet checked |
| `VERIFIED` | The defined checks passed |
| `PARTIAL` | Some scope was completed; coverage is explicitly limited |
| `BLOCKED` | Work cannot proceed until a dependency is resolved |
| `DISPUTED` | Conflicting evidence remains unresolved |
| `SUPERSEDED` | A later record replaces this operational version; history is retained |

Do not use a single overall label to conceal stage-specific gaps. Report status separately for preservation, inventory, provenance, classification, interpretation and review.

## 15. Repository and change control

The repository is the canonical traceability record for the audit method and its derived research records, consistent with ADR-0001.

Rules:

1. Work on the designated research branch until a separate review and merge decision is made.
2. Do not modify the historical `HEX` branch as part of this audit.
3. Do not commit private source content, credentials, restricted third-party material or unreviewed personal data.
4. Commit methodology, registers, reports and permitted derivatives with descriptive messages.
5. Record substantive changes to this protocol in Git history and explain the reason.
6. Never rewrite published branch history to hide an audit correction.
7. Corrections must preserve the prior record or make the supersession explicit.
8. Record tool versions and extraction settings when they materially affect results.

## 16. Required audit outputs

The initial implementation is expected to produce:

- **Artifact register:** one record per source file or export.
- **Integrity manifest:** file size and SHA-256 for each preserved artifact.
- **Channel register:** one record per channel.
- **Block register:** one record per encountered block.
- **Provenance log:** source, metadata, confidence and discrepancies.
- **Classification log:** labels, rationale and auditor.
- **Interpretation records:** evidence-linked analytical readings.
- **Findings log:** discrepancies, omissions, risks and unresolved questions.
- **Audit report:** scope, method, coverage, results, limitations and status.

The exact register formats may evolve after a pilot. Any schema change must be documented and must preserve stable IDs and prior values.

## 17. Completion criteria

The corpus may be described as **structurally inventoried** only when all encountered channels and blocks have records and count discrepancies are reported.

It may be described as **provenance-audited** only when available provenance fields have been assessed and unknowns or conflicts are explicit.

It may be described as **content-audited** only when the declared scope has been classified and reviewed according to this protocol.

It may be described as **genealogically analyzed** only when substantive historical relationships are evidence-linked and distinguish documented influence from conceptual continuity, analogy and retrospective interpretation.

The phrase **fully audited** must not be used unless the report defines the complete scope, demonstrates coverage of that scope, and discloses all exclusions and limitations.

## 18. Initial limitations and open questions

At protocol creation:

- the 32-channel and 1,158-block totals remain provisional;
- the cleaned DOCX and its duplicate/versioned copies have not yet been fully compared;
- original Are.na identifiers, URLs, timestamps and ordering have not yet been reconciled for every block;
- the transformation history from original channel records to cleaned DOCX is not yet fully established;
- privacy and redistribution status must be checked before public reproduction;
- extraction fidelity and attachment coverage remain to be tested.

These limitations are part of the audit record, not defects to conceal.

## 19. Operational rule

**No claim without a source. No interpretation without context. No transformation without a record. No uncertainty disguised as fact.**

---

## Appendix A — Minimum record fields

### Artifact record

`artifact_id, source_id, filename, format, byte_size, sha256, observed_location, file_created_at, file_modified_at, acquisition_or_upload_at, acquisition_method, candidate_role, comparison_status, access_status, notes`

### Channel record

`channel_audit_id, original_channel_id, original_name, artifact_id, original_url, source_location, reported_block_count, observed_block_count, original_order, privacy_status, provenance_confidence, review_status, notes`

### Block record

`block_audit_id, original_block_id, channel_audit_id, artifact_id, source_location, original_position, exact_text_or_restricted_reference, original_url, original_created_at, original_updated_at, extraction_method, completeness, privacy_review, provenance_confidence, classification_status, notes`

### Interpretation record

`interpretation_id, author, date, source_artifact_id, channel_audit_id, block_audit_id, evidence_location, interpretation, rationale, alternatives, relationship_type, related_hex_record, confidence, limitations, review_status`

### Finding record

`finding_id, date_opened, category, affected_record_ids, description, evidence, impact, proposed_action, disposition, status, reviewer, date_closed`

## Appendix B — Pilot recommendation

Before processing the entire archive, run a small pilot using:

- one channel with relatively simple text blocks;
- one channel containing links or attachments;
- one channel with ambiguous, incomplete or mixed-format material.

Use the pilot to test extraction fidelity, identifier stability, metadata capture, privacy review and count reconciliation. Revise the registers only after documenting what the pilot revealed. Then apply the validated method to the full archive.
