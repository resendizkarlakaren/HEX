# Concept Register

**Register ID:** CONCEPT-REGISTER  
**Status:** Active structure · entries under source review

The register tracks terms without freezing their meanings or inventing origins. Original source wording, later interpretation and current proposal must remain distinguishable.

## Required metadata

Each concept record should include:

- **ID:** stable identifier, e.g. `CON-0001`.
- **Term and variants:** current display form and historical spellings.
- **Origin:** earliest known source and confidence in the date.
- **Source wording:** quotation or precise source reference.
- **Knowledge type:** source statement, interpretation, philosophical proposition, normative commitment, hypothesis, model or result.
- **Maturity:** exploratory, proposed, formalized, operationalized, under_test, supported, challenged, revised or deprecated.
- **Operationalization:** not_started, partial, defined, tested or not_applicable, with explanation.
- **Current formulation:** provisional definition.
- **Relations:** related and contrasting concepts.
- **Changes:** related commits and ADRs.
- **Open questions:** unresolved issues.

## Provenance labels

- `SOURCE` — wording directly present in an identified source.
- `INTERPRETATION` — analytical reading of a source.
- `PROPOSAL` — later formulation.
- `HYPOTHESIS` — proposition requiring investigation.
- `FORMALIZATION` — explicit formal or computational definition.
- `RESULT` — outcome produced by a documented method.

Do not collapse multiple historical formulations into one timeless definition. Preserve uncertainty rather than guessing an origin.

See [ADR-0001](../decisions/ADR-0001-git-as-canonical-traceability.md) and [the existing evolution register](../EVOLUTION/CONCEPT-REGISTER.md).
