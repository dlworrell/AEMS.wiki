Execution board: https://github.com/dlworrell/AEMS/issues/40

Project log: https://github.com/dlworrell/AEMS/discussions/41

# AEMS: purpose, local work and delivery phases

**Current work gate: Phase 2 of 5 — Engineering foundation.**
Current phase is the first gate still requiring evidence. Implemented capabilities beyond that gate remain recorded in the source; this is not a percentage-of-code estimate or a new AES certification.

## Purpose and authority

Implements inventories, assessment, evidence packaging and progressive enforcement of Catylist/AES requirements.

Owner repository: [dlworrell/AEMS](https://github.com/dlworrell/AEMS). Catylist inventory class: **control-plane**. Repository code/specifications/ADRs remain authoritative; Wiki and Discussions are coordination views.
Purpose source: [README at the inspected revision](https://github.com/dlworrell/AEMS/blob/9fe3e55a2823c10086f7dc0eabc9cee175f15aba/README.md), Git blob `8e23d18bdf796dce4c76892f2d93250385f25e0f`.

## Phase graph

```mermaid
flowchart LR
  P1["1. Purpose and scope"]
  P2["2. Engineering foundation"]
  P3["3. Bounded implementation"]
  P4["4. Verification and recovery"]
  P5["5. Release and operation"]
  P1 --> P2 --> P3 --> P4 --> P5
  classDef done fill:#d7f5dd,stroke:#257d3e
  class P1 done
  classDef active fill:#fff1b8,stroke:#9d6b00
  class P2 active
```

## Phase exit evidence

| Phase | Evidence needed to clear the gate | Current disposition |
|---|---|---|
| 1. Purpose and scope | Source-backed purpose, ownership, bounded scope and unresolved mission decisions recorded | Observed in the linked source |
| 2. Engineering foundation | Repository identity/manifest, adopted applicability, verified publication, useful CI and traceable local work | Open: reconcile the repository-specific gaps below |
| 3. Bounded implementation | One supported vertical slice and reproducible build/use contract | Retain existing implementations; reconcile the selected slice's evidence |
| 4. Verification and recovery | Functional/negative/security evidence, provenance and restore/rollback exercise | Open until exact-subject evidence is linked |
| 5. Release and operation | Owning release decision, supported limits and durable operating documentation | Not inferred from a passing build or this planning record |

## Next bounded work

- [ ] **1. Map the delivered PR signature preflight and its tests to one reproducible caller fixture, including unsigned-ancestor rejection.**

Planning slice: **30–60 minutes**. Acceptance: a reviewer can follow the resulting source change or retained evidence from its exact commit, reproduce the stated fixture/report, and see every remaining unknown. Split the slice if its implementation exceeds that allowance.

- [ ] **2. Make one current source/test change trigger its existing read-only hosted validation and retain the exact-head result.**

Planning slice: **30–60 minutes**. Acceptance: a reviewer can follow the resulting source change or retained evidence from its exact commit, reproduce the stated fixture/report, and see every remaining unknown. Split the slice if its implementation exceeds that allowance.

- [ ] **3. Reconcile the Proposed AEMS base ADR and Accepted CodeQL addendum with an explicit compatibility and authority table.**

Planning slice: **30–60 minutes**. Acceptance: a reviewer can follow the resulting source change or retained evidence from its exact commit, reproduce the stated fixture/report, and see every remaining unknown. Split the slice if its implementation exceeds that allowance.

## Existing repository work

No existing open repository issue was returned at capture; this board creates the local execution anchor without inventing completed work.

## Coordination and updates

Use Issues for executable tasks and defects; use Discussions for purpose clarification, decisions under review and progress explanations; use the Wiki as the maintained navigation and evidence index. Link existing specifications and ADRs instead of copying competing normative text.
Update this record after a verified source change, not merely after a chat claim. Record the exact PR/merge, test or artifact, current phase and next work gate. Preserve human-owned priorities and historical source links.
Donovan reviews/approves from iOS. Agents produce verified commits and complete authorized merges. No desktop, Working Copy or second signing pass is a dependency for agent-created work.

PM method: the requested Dropbox Senior Project Manager prompt, applied to the repository's actual stack and source. Its website-specific framework examples are not imposed on these projects.
