# AI Skills Digital Passport

**A shareable PDF passport for student AI skills, with public verification and version history.**

Built as a team project at a Business and Technology University (BTU) hackathon.

[My PDF refactor](https://github.com/samkharadzesopio/AI-Skills-Digital-Passport/pull/1) · [My blockchain implementation](https://github.com/bardavelidzelizi7/AI-Skills-Digital-Passport/commit/044264f893dbbfd0d0d44cc2a2af562a1e8df5ea) · [Original team repository](https://github.com/samkharadzesopio/AI-Skills-Digital-Passport)

## How it works

| Import | Issue | Verify |
| --- | --- | --- |
| An administrator previews and confirms student achievement records from Excel or Google Sheets. | The system creates a versioned passport. Students can download and share the PDF. | A reviewer can enter a reference or upload a PDF to check its authenticity and current status. |

An older PDF can still match the original file the university issued, even when a newer version exists. The verifier reports authenticity, version status, and credential validity separately.

## My contribution

I'm **Lizi Bardavelidze**. I worked on the path from the issued PDF to its verification proof.

- **PDF generation.** I contributed to rendering student passports and submitted the [PDF refactor merged into the team repository](https://github.com/samkharadzesopio/AI-Skills-Digital-Passport/pull/1).
- **Blockchain verification.** I implemented [passport proof integration and the replacement lifecycle](https://github.com/bardavelidzelizi7/AI-Skills-Digital-Passport/commit/044264f893dbbfd0d0d44cc2a2af562a1e8df5ea). The system hashes the issued PDF using SHA-256 and can register a cryptographic commitment through a background worker when blockchain verification is enabled.

## Tech stack

**React and TypeScript** for the web interface · **Django and PostgreSQL** for the API and records · **PyMuPDF** for PDF generation · **Solidity and Foundry** for the registry and contract tests.

The team demonstrated blockchain verification on a local Anvil network. [Integration test report](docs/qa/FINAL_TEAM_INTEGRATION.md)

## Team credit

This portfolio repository is a fork of the [original BTU hackathon project](https://github.com/samkharadzesopio/AI-Skills-Digital-Passport), hosted by [@samkharadzesopio](https://github.com/samkharadzesopio).
