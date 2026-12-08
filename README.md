# AI Skills Digital Passport

**A digital passport that turns student achievements into shareable, verifiable AI skills credentials.**

Built as a team project at a Business and Technology University (BTU) hackathon. Administrators import achievement records, students download a versioned PDF passport, and reviewers can check whether a shared passport is authentic and current.

[My PDF refactor](https://github.com/samkharadzesopio/AI-Skills-Digital-Passport/pull/1) · [My blockchain implementation](https://github.com/bardavelidzelizi7/AI-Skills-Digital-Passport/commit/044264f893dbbfd0d0d44cc2a2af562a1e8df5ea) · [Original team repository](https://github.com/samkharadzesopio/AI-Skills-Digital-Passport)

## The problem

Student achievement records often live in separate spreadsheets and course systems. That makes it difficult for students to share a single record of their skills and for reviewers to tell whether a document is authentic or still current. The passport gives students a document they can share and reviewers a public way to check it.

## How it works

| Step | What happens |
| --- | --- |
| **1. Import** | An administrator previews Excel or Google Sheets records, reviews validation results, and confirms an import. Approved sources can also be configured for automatic processing. |
| **2. Issue** | The backend records eligible achievements and credentials, saves a snapshot of the passport version, and renders it as a PDF. |
| **3. Share** | The student can download the PDF, share a verification reference, and view earlier versions from the dashboard. |
| **4. Verify** | A third party can check a reference or upload a PDF without signing in. The result reports document authenticity, version status, and credential validity. |

## PDF and blockchain verification

The backend records a **SHA-256 hash** of the exact bytes of each issued PDF. During public verification, it hashes the uploaded file and looks for a matching issued document. Editing the PDF changes its hash, so the modified file no longer matches that issuance record.

Authenticity and current status are separate. An older PDF can still be authentic even when a newer version exists, and the verifier can report changes to the validity of underlying credentials.

When blockchain integration is enabled, a background worker submits a cryptographic commitment to the Solidity registry. The registry supports authorized issuance, replacement, and revocation. The team exercised the blockchain flow on a local Anvil network. [Integration test report](docs/qa/FINAL_TEAM_INTEGRATION.md)

## My contribution

I'm **Lizi Bardavelidze**. My work focused on the path from generating a passport PDF to verifying it after it was shared.

- **PDF generation.** I contributed to rendering student passports and opened the [PDF refactor merged into the team repository](https://github.com/samkharadzesopio/AI-Skills-Digital-Passport/pull/1).
- **Blockchain proof integration.** I implemented the [passport proof integration and identity replacement lifecycle](https://github.com/bardavelidzelizi7/AI-Skills-Digital-Passport/commit/044264f893dbbfd0d0d44cc2a2af562a1e8df5ea).
- **Verification status.** I worked on [making passport revocation and credential revocation distinguishable](https://github.com/bardavelidzelizi7/AI-Skills-Digital-Passport/commit/858e1b77fe4e72486a3eb6c9004d83005a16b68d) in the verification experience.

## Repository guide

| Folder | What you’ll find |
| --- | --- |
| [`frontend/`](frontend/) | React and TypeScript interfaces for students, administrators, and public reviewers. |
| [`backend/`](backend/) | Django REST API and PostgreSQL models for imports, credentials, issuance, and verification. PDFs are generated with PyMuPDF. |
| [`blockchain/`](blockchain/) | Solidity passport registry, Foundry tests, and scripts for local blockchain verification. |
| [`ops/`](ops/) | Local setup, deployment, and operational documentation. |
| [`docs/qa/`](docs/qa/) | Team integration reports, test evidence, and remaining work. |

For local setup, see the [development guide](ops/LOCAL_DEVELOPMENT.md). It covers the application services and local configuration.

## Team credit

This is a portfolio fork of the [original BTU hackathon team project](https://github.com/samkharadzesopio/AI-Skills-Digital-Passport), hosted by [@samkharadzesopio](https://github.com/samkharadzesopio). The project was built collaboratively.
