<!--
Copyright (c) 2026 Oleksandr Lebidko
SPDX-License-Identifier: AGPL-3.0-only OR LicenseRef-Commercial
Dual-licensed under AGPL-3.0-only and a paid commercial license (LicenseRef-Commercial).
For commercial licensing, contact the author: Oleksandr Lebidko.
-->

# Contributing

Thank you for contributing.

This project uses dual licensing:
- AGPL-3.0-only (open source)
- separate paid commercial license

To preserve the ability to offer commercial licensing, all contributors must sign the Contributor License Agreement (CLA) before contributions can be merged.

## CLA requirement
- A signed CLA is mandatory for every contributor.
- Contributions without a signed CLA cannot be accepted.
- External pull requests must have a successful CLA verification check (EasyCLA or cla-assistant).
- Maintainers may bypass in exceptional cases using the `cla:override` label.

## What the CLA does (summary)
- You keep your own copyright.
- You grant the project owner a perpetual, irrevocable, worldwide, royalty-free license to use, copy, modify, distribute, and sublicense your contribution.
- You explicitly allow relicensing under any license model, including commercial/proprietary licenses.
- Contributions remain available under AGPL-3.0-only in the open-source distribution.

## How to sign
Use one of these standard workflows:
- Linux Foundation EasyCLA: https://easycla.lfx.linuxfoundation.org
- cla-assistant based workflow: https://github.com/cla-assistant/cla-assistant

## Pull request checklist
- Ensure all added/updated files are in English.
- Ensure your contribution includes required licensing/copyright notice.
- Exception: files under `.github/**` are exempt from the standard license header block requirement.
- Ensure your CLA status is signed and valid.
- Ensure CLA verification check is green (for external contributors).
- Ensure docs and protocol changes are consistent across related specs.

## Repository settings (mandatory)
- Branch protection MUST require successful status checks before merge.
- `CLA Gate` from `.github/workflows/policy-guards.yml` MUST be configured as a required check.
- Only maintainers may apply `cla:override`, and only for exceptional documented cases.

## Legal sync checklist
- If `CLA.md` changes, review and update `CONTRIBUTING.md` and `LICENSE.md` if needed.
- If `LICENSE.md` changes, verify references in `LICENSE` and `LICENSES/` remain correct.
- If licensing model wording changes, ensure SPDX headers remain consistent across repository markdown files.

## Policy hierarchy
- Workflow-enforced checks in `.github/workflows/` are authoritative for merge blocking.
- CONTRIBUTING.md defines contributor process and expectations.
- `.github/copilot-instructions.md` defines AI writing policy for repository files.
- If policy text and workflow checks diverge, workflow-enforced checks take precedence for merge decisions.

## Coding and docs conventions
- Keep repository files in English.
- Keep protocol changes explicit and backwards-compatibility impact documented.
- Do not introduce external blockchain/subnet dependencies into this project architecture.
- Keep licensing docs synchronized: `LICENSE`, `LICENSE.md`, `LICENSES/AGPL-3.0.txt`, and `LICENSES/LicenseRef-Commercial.txt`.

## Markdown maintenance guardrails
- Keep README heading anchors stable when updating section titles.
- If a heading is renamed in `README.md`, update quick-navigation anchor links in the same change.
- When adding protocol error codes, update `docs/ERROR-CODES-v1.md` before or together with RFC/WIRE edits.
- When introducing a new flow file, add status/version/bundle-baseline metadata and update `docs/flows/INDEX.md`.

By submitting a contribution, you confirm that you have read and agree with this CONTRIBUTING policy and the CLA process.
