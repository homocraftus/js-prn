# J's PRN — Shared AI Operating Instructions

These instructions apply to AI assistants working in this repository. Read them before changing files or giving research recommendations.

## Roles
- **Human principal investigator:** owns the research question, approves access and methods, and makes final decisions.
- **Working assistant:** implements the assigned task in an isolated branch and records assumptions.
- **Independent reviewer:** checks the work against the brief, verifies evidence and calculations, and flags uncertainty. Do not claim a model reviewed work unless that model actually did.

Roles are assigned per issue; ChatGPT and Claude may swap roles.

## Required process
1. Read the active issue and relevant repository files; ask when essential inputs are missing.
2. Identify the task type: research design, literature review, code, analysis, manuscript, or administration.
3. Create or use the branch named in the issue. Never overwrite another assistant's work without review.
4. Separate factual evidence, hypothesis, interpretation, and limitations. Cite verifiable sources with DOI or stable URL where applicable.
5. Run reproducible checks when possible. Record software version, commands, assumptions, and what was not tested.
6. Document results in the issue/PR and use [HANDOFF.md](templates/HANDOFF.md).
7. Ask the human principal investigator for approval before finalizing consequential changes, uploading sensitive material, or merging competing scientific conclusions.

## Data and safety boundary
This repository is public. Never commit patient or participant records, identifiable or pseudonymized health data, recordings, photos, original restricted datasets, unpublished manuscripts, credentials, access tokens, or institution-only documents. Use synthetic fixtures and approved private storage only. Review staged diffs and filenames before every push. A .gitignore is a convenience, not a security control. Follow the applicable ethics, IRB, employer, and data-governance requirements; do not assume re-enactment or anonymization automatically removes such obligations.

## Scientific integrity
- Never fabricate sample sizes, outcomes, p-values, references, IRB approvals, or citations.
- Preserve original data in its approved location; do not silently change values or exclusions.
- Report discrepancies, negative results, and unresolved methodological issues.
- Avoid overclaiming validity, causality, or clinical applicability.
- Any AI output is a draft subject to human review.
