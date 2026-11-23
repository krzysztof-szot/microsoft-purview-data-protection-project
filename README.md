<h1 align="center">Microsoft Purview Data Protection &amp; Governance Project</h1>

<p align="center"><strong>SharePoint Online · Information Protection · Data Loss Prevention · Data Lifecycle Management</strong></p>

<p align="center">
  <img alt="5 documented lab stages" src="https://img.shields.io/badge/LABS-5%20DOCUMENTED-6f42c1?style=for-the-badge">
  <img alt="Educational lab completed" src="https://img.shields.io/badge/STATUS-COMPLETED-238636?style=for-the-badge">
  <img alt="23 evidence screenshots" src="https://img.shields.io/badge/EVIDENCE-23%20SCREENSHOTS-0078D4?style=for-the-badge">
</p>

<p align="center">
  <img alt="Microsoft Purview" src="https://img.shields.io/badge/Microsoft-Purview-0078D4?style=flat-square">
  <img alt="SharePoint Online" src="https://img.shields.io/badge/Microsoft-SharePoint%20Online-038387?style=flat-square">
  <img alt="Data Loss Prevention" src="https://img.shields.io/badge/Purview-Data%20Loss%20Prevention-5C2D91?style=flat-square">
  <img alt="Data Lifecycle Management" src="https://img.shields.io/badge/Purview-Data%20Lifecycle%20Management-805AD5?style=flat-square">
  <img alt="PowerShell reporting" src="https://img.shields.io/badge/PowerShell-Classification%20Reporting-3973B9?style=flat-square">
  <img alt="24 validation checks passed" src="https://img.shields.io/badge/VALIDATION-24%20PASS-238636?style=flat-square">
</p>

<p align="center">
  <a href="#project-overview">Overview</a> ·
  <a href="#demonstrated-outcomes">Outcomes</a> ·
  <a href="#target-architecture">Architecture</a> ·
  <a href="#featured-implementation-evidence">Featured evidence</a> ·
  <a href="#implementation-progress">Lab roadmap</a> ·
  <a href="#supporting-documentation">Documentation</a> ·
  <a href="#security-design-principles">Security principles</a>
</p>

A hands-on Microsoft Purview lab for **Baltic Finance**, a fictional organization that shares routine documents with an external partner and restricts access to confidential finance cases.

The project follows a controlled guest from baseline access through DLP enforcement, audit investigation and recovery. It also verifies automatic sensitivity labeling and shows where SharePoint preserves a labeled file after user deletion.

## Project Overview

**Completed educational scope.** The five-stage lab was completed on **22 November 2026**. The lab recorded **24 passing validation checks**, **23 published screenshots** and a **30-document synthetic corpus**. [Test matrix](tests/test-matrix.csv) · [Evidence index](evidence/README.md)

The core scenario runs in a dedicated SharePoint pilot site. Microsoft 365 Business Premium provides the baseline. The pilot account's Information Protection and Governance add-on was verified before testing service-side auto-labeling. [Tenant readiness](docs/readiness.md#advanced-labeling-entitlement-check)

## Explore the Project

| Architecture | Implementation | Validation | Evidence |
| :---: | :---: | :---: | :---: |
| [View design](#target-architecture) | [Browse labs](#quick-lab-index) | [Open tests](tests/README.md) | [Open screenshots](evidence/README.md) |
| SharePoint pilot and Purview policy flow | Five documented stages | Positive, negative and recovery checks | Captures and audit observations |

## Technologies and Concepts

| Area | Implemented technologies and concepts |
| --- | --- |
| Microsoft Purview Information Protection | Custom sensitive information types (SITs), manual sensitivity labels and service-side automatic labeling |
| SharePoint Online | Dedicated pilot site, separate test libraries and named guest sharing |
| Data Loss Prevention | Simulation, site-scoped external access restriction and controlled policy rollback |
| Microsoft Purview Audit | Correlation by file, matching rule, action and UTC timestamp |
| Data Lifecycle Management | Retain-only label, user deletion and Preservation Hold Library verification |
| PowerShell | Read-back of retention settings and reproducible classifier scoring |

## Demonstrated Outcomes

| Security objective | Recorded outcome |
| --- | --- |
| Detect finance cases with fewer false positives | Contextual v2 reduced tuning false positives from **3 to 0** and detected all **8** finance cases. In a separate 10-document holdout, it detected all **4** finance cases and left all **6** controls unmatched. [Classifier comparison](docs/capstone.md#classifier-comparison) |
| Verify sensitivity labeling | Two manually assigned labels persisted in SharePoint. The automatic policy assigned **BFL Finance Confidential** to the finance file, and the neutral control stayed unlabeled. [Manual labeling](evidence/README.md#manual-label-persistence) · [Automatic labeling](evidence/README.md#automatic-sensitivity-label-simulation) |
| Restrict guest access to a finance case | The guest received **HTTP 403** for `BFL-005.docx`. The neutral file `BFL-021.docx` opened in view-only mode, and an internal user could still open the protected file. [Enforcement tests](evidence/README.md#access-after-policy-activation) |
| Investigate the DLP match | Audit associated `BFL-005.docx` with the enabled rule and recorded `SPAccessTimeControl`. [Audit readback](evidence/README.md#dlp-audit-correlation) |
| Verify recovery and revoke test access | Both enforcement links opened for the guest after rollback. Each returned **This link has been removed** after revocation. [Rollback](evidence/README.md#rollback-verification) · [Closeout](evidence/README.md#pilot-closure) |
| Preserve a file after user deletion | The operator confirmed a 30-day retain-only label, deleted the labeled test copy and found the retained copy in the system library. [Retention evidence](evidence/README.md#retention-label-pilot) |

## Featured Implementation Evidence

[All 23 screenshots and supporting observations](evidence/README.md) · [Capstone timeline](docs/capstone.md#timeline)

<table>
<tr>
<td width="50%" align="center">
  <a href="evidence/stage-01/09-SIT-02-v2-retest-BFL-006.png"><img src="evidence/stage-01/09-SIT-02-v2-retest-BFL-006.png" alt="Purview shows the detected case ID and supporting keyword for BFL-006.xlsx" width="100%"></a><br>
  <strong>Contextual classifier</strong><br>
  <sub>Purview matched the case ID with its supporting phrase.</sub>
</td>
<td width="50%" align="center">
  <a href="evidence/stage-02/03-SIM-01-BFL-005-match.png"><img src="evidence/stage-02/03-SIM-01-BFL-005-match.png" alt="Completed DLP simulation with 13 files scanned and BFL-005.docx listed as the match" width="100%"></a><br>
  <strong>SharePoint DLP simulation</strong><br>
  <sub>The pilot scan reported one match across 13 files.</sub>
</td>
</tr>
<tr>
<td width="50%" align="center">
  <a href="evidence/stage-02/04-DLP-02-guest-denied-BFL-005.png"><img src="evidence/stage-02/04-DLP-02-guest-denied-BFL-005.png" alt="HTTP 403 response captured during the guest access test" width="100%"></a><br>
  <strong>Guest access denied</strong><br>
  <sub>BFL-005.docx returned HTTP 403 during enforcement.</sub>
</td>
<td width="50%" align="center">
  <a href="evidence/stage-04/01-RBK-01-guest-recovery-BFL-005.png"><img src="evidence/stage-04/01-RBK-01-guest-recovery-BFL-005.png" alt="Guest viewing BFL-005.docx in Word for the web after DLP rollback" width="100%"></a><br>
  <strong>Guest access restored</strong><br>
  <sub>The guest reopened BFL-005.docx through the enforcement link after rollback.</sub>
</td>
</tr>
<tr>
<td width="50%" align="center">
  <a href="evidence/stage-03/02-AUTO-02-sharepoint-label-applied.png"><img src="evidence/stage-03/02-AUTO-02-sharepoint-label-applied.png" alt="SharePoint Sensitivity column showing the applied finance label and an unlabeled neutral control" width="100%"></a><br>
  <strong>Automatic sensitivity labeling</strong><br>
  <sub>The finance case received BFL Finance Confidential. The neutral control stayed unlabeled.</sub>
</td>
<td width="50%" align="center">
  <a href="evidence/stage-03/05-RET-03-preservation-hold-library.png"><img src="evidence/stage-03/05-RET-03-preservation-hold-library.png" alt="SharePoint Preservation Hold Library showing a retained copy of the deleted RET-BFL-023 file" width="100%"></a><br>
  <strong>Retained copy after deletion</strong><br>
  <sub>The Preservation Hold Library showed the retained RET-BFL-023 copy.</sub>
</td>
</tr>
</table>

## Target Architecture

```mermaid
flowchart LR
    Author["Finance pilot user"] --> Finance["SharePoint · Finance-Test"]
    Finance --> DLP{"Purview DLP · external sharing and contextual SIT"}
    DLP -->|"Neutral file BFL-021"| Allow["Guest views the approved file"]
    DLP -->|"Finance case BFL-005"| Deny["Guest access restricted"]
    Deny --> Audit["Purview Audit · correlate file and rule"]
    Audit --> Recovery["Disable policy and retest enforcement links"]
    Author --> Retention["SharePoint · Retention-Test"]
    Retention --> Label["Apply a 30-day retain-only label"]
    Label --> Delete["User deletes the labeled test copy"]
    Delete --> Preserve["Verify the Preservation Hold Library"]
```

## Implementation Progress

### Quick Lab Index

| Stage | Lab | Implementation and evidence | Status |
| :---: | --- | --- | :---: |
| 00 | Tenant readiness and pilot scope | [Readiness review](docs/readiness.md) · [Guest baseline](evidence/README.md#named-guest-access-baseline) | Complete |
| 01 | Classification and sensitivity labeling | [Classifier comparison](docs/capstone.md#classifier-comparison) · [Manual label persistence](evidence/README.md#manual-label-persistence) | Complete |
| 02 | DLP simulation, enforcement and audit | [Lab procedure](docs/lab-guide.md#4-simulate-and-enforce-dlp) · [DLP evidence](evidence/README.md#dlp-rule-validation) | Complete |
| 03 | Automatic labeling and retention | [Lab procedure](docs/lab-guide.md#5-verify-retention-and-optional-auto-labeling) · [Retention evidence](evidence/README.md#retention-label-pilot) | Complete |
| 04 | Guest recovery and closeout | [Capstone timeline](docs/capstone.md#timeline) · [Closeout evidence](evidence/README.md#pilot-closure) | Complete |

### Detailed Lab Notes

<details>
<summary><strong>Stages 00–01 · Pilot setup and classifier tuning</strong></summary>

The pilot used named-file sharing with a controlled guest. The first v2 draft stored a keyword-only pattern. The phrase-only diagnostic and rule read-back exposed the discrepancy before the corrected classifier was evaluated on the holdout. [Pilot setup](docs/lab-guide.md#1-establish-the-pilot-boundary) · [Pattern diagnosis](evidence/README.md#initial-attempt-and-readback)

</details>

<details>
<summary><strong>Stage 02 · DLP policy evaluation</strong></summary>

The enforced rule combined external sharing and the corrected contextual SIT. A second policy evaluated the sensitivity label in simulation. Its report showed three entries with the labeled workbook's name, `BFL-022.xlsx`. [DLP rules](docs/lab-guide.md#4-simulate-and-enforce-dlp) · [Label-based simulation](evidence/README.md#sensitivity-label-simulation)

</details>

<details>
<summary><strong>Stages 03–04 · Lifecycle tests and closure</strong></summary>

The retain-only setting starts its 30-day period at labeling. The pilot user deleted the labeled file, and a site administrator verified the retained copy in the system library. [Lifecycle procedure](docs/lab-guide.md#5-verify-retention-and-optional-auto-labeling) · [Retention evidence](evidence/README.md#retention-label-pilot)

</details>

## Supporting Documentation

| Resource | Purpose |
| --- | --- |
| [Lab guide](docs/lab-guide.md) | Configuration, expected behavior and rollback procedures |
| [Triage runbook](docs/runbook.md) | Investigation steps and evidence collection for a DLP match |
| [Capstone](docs/capstone.md) | Acceptance criteria, event timeline and classifier results |
| [Synthetic fixture manifest](fixtures/manifest.csv) | Ground truth for 12 finance cases, 8 near matches and 10 neutral controls |
| [Classification results](tests/classification-results.csv) · [PowerShell scorer](scripts/Measure-SitClassification.ps1) | Per-file observations and repeatable confusion matrices |

## Security Design Principles

- Scope policy changes to the dedicated pilot site and validate external access with an authenticated guest.
- Use a neutral control and an internal account to test what remains accessible during enforcement.
- Reuse the enforcement links for rollback validation, then revoke each test link.
- Publish synthetic fixtures and reviewed evidence. Keep raw audit exports and sharing links private.

## Final Recorded State

| Control | State at closeout |
| --- | --- |
| Guest access | Both temporary links returned **This link has been removed**. [Closeout readback](evidence/README.md#pilot-closure) |
| SharePoint DLP | **BFL SharePoint External Access** was **Off** and **Sync completed**. [Rollback readback](evidence/README.md#rollback-verification) |
| Automatic sensitivity labeling | **BFL SharePoint Auto-Label Pilot** was **Off**. Four sensitivity labels remained visible in **Finance-Test**. [Label inventory](evidence/README.md#pilot-closure) |

## Evidence Boundaries

The classifier results cover the 30 synthetic lab documents. The audit event identifies the rule, file and recorded action. Guest access comes from the observed allow, deny and recovery tests. The original baseline links were unavailable by the first enforcement retest, so the comparison after activation uses the retained enforcement links. The retention test verified the configured 30-day period and directly observed a preserved copy after deletion. [Evidence index](evidence/README.md) · [Capstone timeline](docs/capstone.md#timeline)

## Repository Structure

| Path | Contents |
| --- | --- |
| [docs/](docs/) | Readiness review, implementation guide, triage runbook and capstone |
| [evidence/](evidence/README.md) | 23 screenshots across Stages 00–04, with captions and observations |
| [fixtures/](fixtures/README.md) | Synthetic documents and ground-truth manifest |
| [tests/](tests/README.md) | Test matrix and classifier observation register |
| [scripts/](scripts/) | PowerShell classification scorer |

## Related Projects

[Microsoft 365 Administration & Support](https://github.com/krzysztof-szot/m365-administration-support-project) · [Hybrid Enterprise Security](https://github.com/krzysztof-szot/hybrid-enterprise-security-project) · [IAM PowerShell Automation](https://github.com/krzysztof-szot/iam-powershell-automation-project) · [Microsoft Entra Identity & Access](https://github.com/krzysztof-szot/entra-identity-access-project)
