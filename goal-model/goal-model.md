# GOSPL Goal Model (Task 5)

**Project:** GOSPL – Shareholder Governance Platform (Reference Company: Kesko Oyj)  
**Notation:** iStar 2.0 (modeled with [piStar v2.1.0](https://www.cin.ufpe.br/~jhcp/pistar/))  
**Editable Source File:** [`goal-model.txt`](./goal-model.txt)  
**Diagram Image:** [`goal-model.png`](./goal-model.png)  
**Derived From:** [PIBA](../PIBA/PIBATemplate.tex) and [Stakeholder Analysis (S01–S10)](../Stakeholders/GOSPL_Stakeholder_Register.md)

---

## Diagram Overview

![GOSPL Goal Model](./goal-model.png)

---

## 1. How to Open and Edit in piStar

1. Open [piStar](https://www.cin.ufpe.br/~jhcp/pistar/tool/).
2. Click **File → Load Model**, select `goal-model/goal-model.txt`, and click **Load model**.
3. *(Optional)* Click **Options → Pixel-perfect links** to tighten link endpoints.
4. Click **File → Save Image** to export an updated **PNG** or **SVG** (and print the SVG to PDF when preparing the final Task 11 deliverable).

---

## 2. Goal Hierarchy (AND / OR Refinements)

All system goals, tasks, resources, and quality goals are modeled inside the **`GOSPL Platform`** (`Agent`) boundary.  
In iStar 2.0 notation:
* **AND-refinement** (`—|`): *All* child sub-goals/tasks must be fulfilled.
* **OR-refinement** (`▲`): *At least one* alternative fulfills the parent goal.

### Root Goal
| ID | Type | Name | Refinement | Source / Rationale |
|---|---|---|---|---|
| **G0** | Goal | Enable Flexible, Accurate & Compliant AGM Voting | **AND** → G1, G2, G3, G4 | PIBA; S09 Product Vision (*Ease, Accuracy, Validity*) |

### Main Functional Goals & Sub-Goals
| ID | Type | Name | Parent | Refinement | Source / Stakeholder Concerns |
|---|---|---|---|---|---|
| **G1** | Goal | Support Flexible Shareholder Voting | G0 | **AND** → G1.1, T1.2 | PIBA Problem/Benefit 1; S01, S02 |
| **G1.1** | Goal | Cast & Revise Votes Before Deadline | G1 | **OR** → T1.1a, T1.1b | PIBA Benefit 1; S01-C04, S02-C02 |
| **T1.1a** | Task | Submit / Revise Single Ballot | G1.1 | Leaf | S01-C01, S01-C04 (Individual workflow) |
| **T1.1b** | Task | Execute Bulk & Split Voting | G1.1 | Leaf | S02-C02, S02-C04 (Institutional workflow) |
| **T1.2** | Task | Confirm Recorded Votes | G1 | Leaf | S01-C05 |
| **G2** | Goal | Enable Real-Time Proxy Delegation | G0 | **AND** → T2.1, T2.2, T2.3 | PIBA Problem/Benefit 2; S02-C01, S03-C01–C03 |
| **T2.1** | Task | Assign Scoped Power of Attorney | G2 | Leaf | PIBA Idea 1; S02-C01 |
| **T2.2** | Task | Validate Delegation Authority | G2 | Leaf | S02-C01, S03-C02, S05-C03 |
| **T2.3** | Task | Revoke Delegation & Notify Proxy | G2 | Leaf | PIBA Benefit 2; S03-C03 |
| **G3** | Goal | Ensure Accurate Voting Power Allocation | G0 | **AND** → T3.1, T3.2, T3.3 | PIBA Problem/Benefit 3; S01-C02, S05-C03, S08-C01 |
| **T3.1** | Task | Load Shareholding & Ownership Data | G3 | Leaf (needs **R3.1**) | S05-C03, S08-C01 |
| **R3.1** | Resource | Share Registry Records | Needed by T3.1 | Resource | PIBA Idea 2; S08-C01 |
| **T3.2** | Task | Verify Shareholder Eligibility | G3 | Leaf | S01-C02, S05-C03 |
| **T3.3** | Task | Compute Share-Class Weighted Votes | G3 | Leaf | PIBA Benefit 3; S01-C02 |
| **G4** | Goal | Enforce Veto Rights & Compliant Tallying | G0 | **AND** → T4.1, T4.2, T4.3, T4.4 | PIBA Problem/Benefit 4 & Idea 4; S05, S06, S07 |
| **T4.1** | Task | Validate Veto Eligibility & Window | G4 | Leaf | PIBA Problem/Benefit 4 |
| **T4.2** | Task | Apply Veto & Rules in Tally | G4 | Leaf | PIBA Idea 2; S05-C06, S06-C02 |
| **T4.3** | Task | Log Immutable Audit Trail | G4 | Leaf | PIBA Idea 4; S02-C03, S06-C03 |
| **T4.4** | Task | Provide Evidence for Verification | G4 | Leaf | S05-C06, S07-C01 |

---

## 3. Quality Goals (Softgoals)

| ID | Quality Goal | Source / Stakeholder Concerns |
|---|---|---|
| **QG1** | Voting Flexibility | PIBA Benefits 1 & 2; S01-C04 |
| **QG2** | Simplicity & Usability | S01-C01, S09 (*Ease*) |
| **QG3** | Timely Result Finalization | S05-C04, S05-C06 |
| **QG4** | Legal & Procedural Compliance | S06-C02, S09 (*Validity*) |
| **QG5** | Voting Accuracy & Integrity | PIBA Benefits 3 & 4; S07-C01, S09 (*Accuracy*) |
| **QG6** | Auditability & Transparency | PIBA Idea 4; S02-C03, S06-C03 |
| **QG7** | Confidentiality & Privacy | S01-C06, S08 |

---

## 4. Contribution Relationships & Stakeholder Trade-Offs

| Source Element | Contribution | Target Quality Goal | Rationale / Reflected Stakeholder Conflict |
|---|---|---|---|
| **T1.1a** (Single Ballot) | `help` | **QG2** (Simplicity & Usability) | Simple voting flow keeps participation accessible for individual shareholders (**S01**). |
| **T1.1b** (Bulk & Split Voting) | `hurt` | **QG2** (Simplicity & Usability) | Advanced institutional tools increase UI complexity (**S01 vs. S02**). |
| **G1.1** (Cast & Revise Votes) | `make` | **QG1** (Voting Flexibility) | Directly fulfills PIBA Benefit 1 (revising votes before deadline). |
| **T2.1** (Assign Scoped PoA) | `make` | **QG1** (Voting Flexibility) | Directly fulfills PIBA Benefit 2 (real-time delegation). |
| **T2.2** (Validate Delegation Authority) | `help` | **QG4** (Legal & Procedural Compliance) | Prevents unauthorized or duplicate delegated votes (**S02, S03, S06**). |
| **T2.3** (Revoke Delegation & Notify Proxy) | `help` | **QG1** (Voting Flexibility) | Lets shareholders withdraw proxy rights in real time. |
| **T2.3** (Revoke Delegation & Notify Proxy) | `hurt` | **QG3** (Timely Result Finalization) | Late delegation revocations complicate timely vote closing (**S01–S03 vs. S05**). |
| **T3.2** (Verify Shareholder Eligibility) | `help` | **QG4** (Legal & Procedural Compliance) | Ensures only eligible shareholders vote on permitted resolutions. |
| **T3.3** (Compute Share-Class Weighted Votes) | `make` | **QG5** (Voting Accuracy & Integrity) | Allocates exact voting weights per share class and ownership records. |
| **T4.1** (Validate Veto Eligibility & Window) | `help` | **QG5** (Voting Accuracy & Integrity) | Blocks unauthorized veto attempts outside rules/window. |
| **T4.2** (Apply Veto & Rules in Tally) | `make` | **QG5** (Voting Accuracy & Integrity) | Ensures voting tallies reflect valid vetoes and rules. |
| **T4.3** (Log Immutable Audit Trail) | `make` | **QG6** (Auditability & Transparency) | Provides an immutable record of voting activities for legal compliance. |
| **T4.3** (Log Immutable Audit Trail) | `hurt` | **QG7** (Confidentiality & Privacy) | Retaining detailed vote logs creates privacy tension (**S06/S07 vs. S01–S03**). |
| **T4.4** (Provide Evidence for Verification) | `help` | **QG5** (Voting Accuracy & Integrity) | Enables Voting Scrutineers (**S07**) to verify counting accuracy. |
| **T4.4** (Provide Evidence for Verification) | `hurt` | **QG7** (Confidentiality & Privacy) | Exposing verification records requires strict access limits (**S07 vs. S01–S03**). |

---

## 5. Assumptions & Revision Triggers

* **Assumptions:** Specific Finnish Companies Act / Kesko Oyj AGM rules regarding late vote revisions, split voting, and veto eligibility remain provisional until validated in **Task 3 (Requirements Sources)**.
* **Revise when:** Task 3 legal/domain sources restrict any modeled goal or task, Task 4 (Domain Model) updates terminology, or Tasks 6–8 introduce unjustified features or new goal conflicts.
