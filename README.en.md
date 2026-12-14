# Technical Documentation Studio

<!-- TDS-GITHUB-EN-001 · EN v0.3 · 2026-12-14 -->

Technical documentation for teams that deploy, operate, and hand over software. We write runbooks, deployment guides, tutorials, API documentation, and operator guides. When validation is in scope, we run the agreed procedures and record the versions, checks, and results.

[Polski](README.md) · [TDS website](https://tds.echozeroops.com/)

## Work samples

| Sample | What you can evaluate |
| --- | --- |
| [Back up and restore two directory states with restic](samples/en/restic-backup-and-restore.md) | A Debian tutorial with versioned prerequisites, two snapshots, and recovery checks that compare file paths and SHA-256 hashes. |
| [Verify a Docker Compose deployment before acceptance](samples/en/docker-compose-deployment-acceptance.md) | An operator runbook with checks for startup, restart, and recovery, including a stop condition when a service returns HTTP 200 with the wrong release. |

[ARTEX Operator Guide and Course v1.0 (Polish)](https://github.com/echozeroops/artex-tutorial-pl/tree/0b5ef604ca626f22ac25d7f6be40b4ea8be365ad) is a separate published documentation project covering architecture, deployment, UI and API reference, agent tools, and Model Context Protocol (MCP) integrations.

## Services

- **Technical writing.** Runbooks, quickstarts, deployment and handover guides, API references, and operator documentation for automation and AI systems.
- **Documentation validation.** Execute agreed procedures in a defined environment and record expected and observed results, discrepancies, and suggested corrections.
- **Documentation maintenance.** Update instructions when software, configuration, or infrastructure changes and identify which checks need to be repeated.
- **Technical localization.** Adapt technical materials for Polish-speaking readers while preserving commands, interface labels, and expected behavior.

## How we work

1. Define who will use the document, what they need to accomplish, and which versions it covers.
2. Agree on deliverables, access, and acceptance criteria.
3. Write and review the documentation. Execute procedures included in the agreed validation scope.
4. Hand over the documents with the results of any checks performed and the conditions that should trigger another review.

### Methodology and standards

We use [ISO/IEC/IEEE 26514:2022](https://www.iso.org/standard/77451.html) and [ISO/IEC/IEEE 26513:2026](https://www.iso.org/standard/89070.html) as references for designing, reviewing, and testing software documentation. We agree on the scope of verification and the evidence to record for each project.

[Contact Technical Documentation Studio](mailto:echozero@riseup.net)
