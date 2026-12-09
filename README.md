# Parcel Dispatch Management System — Formal Verification & Continuous Validation (SV&V OEL)

Repository containing controlled verification artifacts, formal state-transition models, Hoare-style operation specifications, invariant constraints, and continuous integration (CI) validation evidence for the **Parcel Dispatch Management System**.

## Repository Index

| Artifact ID | File Path | Description | Version | Status |
| :--- | :--- | :--- | :--- | :--- |
| **ART-01 / ART-03** | [`docs/01-requirements-and-artifacts.md`](docs/01-requirements-and-artifacts.md) | System Requirements Specification (SRS), Static Defect Log, Artifact Register, and Domain Glossary. | `v1.1` | Baselined |
| **ART-02** | [`docs/02-formal-model-and-verification.md`](docs/02-formal-model-and-verification.md) | State-Transition Table, Valid/Invalid Guards, Hoare Pre/Postconditions, Formal Invariants, and TOCTOU Counterexample Trace. | `v1.0` | Approved |
| **ART-04** | [`docs/03-validation-and-ci-evidence.md`](docs/03-validation-and-ci-evidence.md) | User-Perspective Release Validation Checklist, CI Pipeline Sequence, Evidence Register, and Failure Gate Policy. | `v1.0` | Verified |
| **CI-CFG** | [`.github/workflows/ci-validation.yml`](.github/workflows/ci-validation.yml) | Declarative CI validation pipeline configuration matching the 4-stage verification workflow. | `v1.0` | Active |

## Quick Overview of System States
`REQUESTED` $\rightarrow$ `ACCEPTED` $\rightarrow$ `READY_FOR_DISPATCH` $\rightarrow$ `DISPATCHED` *(with `EXCEPTION` handling for damaged parcels or unavailable collection points)*.
