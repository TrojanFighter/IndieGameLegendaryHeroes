# Contributing and submitting changes

[中文原文](../../CONTRIBUTING.md) · [English entry](README.md) · [Bilingual maintenance](../../docs/bilingual-maintenance.md)

> DRAFT translation; no human translation approval is recorded. English may lag behind the Chinese source. Check the [registry](../manifest.json) and linked source before relying on it.

This repository studies the production conditions of developers and small teams. Prioritize factual corrections, sources, timelines, counterexamples and evidence pointers. Follow the evidence hierarchy and limits on extrapolation in [AGENTS.md](../../AGENTS.md).

See the [Research Authority / Ownership Map](../../schemas/research-authority-map.md) for canonical owners and authority order, and the [Signal / Decision-Posture Protocol](../../schemas/signal-decision-protocol.md) for weak oral reports, rumors, author recollections and unindexed leads.

## Start work

1. Create a single-task branch from the latest cleaned `origin/main`. Check the full newly introduced history of older branches before merging them.
2. Use a separate conversation for public research, loading only this repository and public sources. Do not continue a conversation that mixes private-project context.
3. Classify inputs first: traceable facts go to Evidence; weak oral reports or rumors go to Signal; author interpretations are marked H / Author-Origin; never write raw inputs directly into Claims.
4. Write Case / Evidence / Claim records before summaries or reader-facing prose. Leave unsupported details UNKNOWN and mark interpretations H.
5. Do not import private-project files, conversations, paths, budgets, staffing, plans or designs. Removing names or paraphrasing does not turn them into public sources.

Reusable scope for a research assistant:

> Work only in this public research repository. Use verifiable public sources and its research records. Do not read or map private projects. Record evidence and uncertainty before conclusions. Weak signals must not be promoted automatically into Evidence. General Transfer sections address unspecified groups of developers and must not guide any private project's current execution.

## Weak signals / oral reports / rumors

If an item warrants verification but does not yet meet the Evidence bar:

- Use the GitHub Issue template for weak signals / oral reports / rumors, or record a `SIG-XXX` file under `sources/research-intake/signals/`;
- A Signal can change verification priorities, but cannot raise Case `evidence_strength` or promote a Claim status;
- For time-sensitive questions, `WATCH / PROBE / HEDGE / ACT / NO_ACTION` may be recorded as an auditable decision posture, not a factual status, and does not automatically trigger action;
- Unauthorized private source identities, private chat transcripts, screenshots, contracts or de-anonymizable details must never enter this public repository.

## Before committing

- Read the actual changes, not only a generated summary: source important facts, clarify the definitions of amounts, team size and development start dates, and preserve UNKNOWN, H, Signal and opposing evidence.
- Check anonymous private information and passages that map a public case into what our own project should do now.
- Stage only files belonging to this task. Review the staged diff and commit message; do not include unrelated research or manuscript edits.
- Install the local hooks described in the [isolation policy](../../docs/public-research-boundary.md) and run `python tools/private_content_guard.py --staged`. Repair missing rules rather than bypassing the check.
- Run checks relevant to the change. For translations run `python tools/translation_lint.py`.
- The local pre-push hook checks newly introduced history. GitHub checks run after uploading and cannot replace local checks.

## PRs and other public surfaces

Use the PR template to state scope, evidence and verification. Manually review PR titles and bodies, Issues, comments, screenshots, attachments and external links; local terminology hooks do not cover these surfaces. Do not publish private rule lists, raw matches, contaminated history backups or raw audit data.

Automated checks are one layer of prevention. Passing a name scan does not establish that anonymous private information is absent. Industry terminology alone is not evidence of a leak.

## Case graduation

`REVIEW-READY` is only a derived machine eligibility state, not a new formal Case status. Machines must not automatically promote a Case to `REVIEW` or `STABLE`.

Before formal graduation, perform an adversarial review under [Case Graduation](../../schemas/case-graduation.md). A Case may enter `STABLE` with clearly classified UNKNOWN / H / weak Signal items; true blockers are unresolved questions that materially affect core explanations and still have a reasonable verification path.

## Translation and rights

Chinese originals and their Case / Evidence / Claim records remain the research basis. English uses the same IDs and does not create a second facts ledger. Register translation status and source version under the [bilingual policy](../../docs/bilingual-maintenance.md).

Public research, formal manuscripts and third-party materials follow separate rights under [LICENSE-CONTENT](../../LICENSE-CONTENT). Official translations require maintainer authorization. Publication permission for third-party translation submissions must be agreed separately; CC BY-NC-ND does not imply permission to publish derivatives. Submitting a contribution does not automatically authorize use of a contributor's original prose in a future commercial book.
