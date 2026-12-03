# DagzTagz ethos

This is how we build the public DagzTagz tools. It is written down so a new repo can start from the same page.

These principles come from work that is already in the open: licenses, responsible-use notices, a published self-audit, and the way the tools actually run. This file is a statement of intent. It does not change any repository license, and it is not legal, financial, or medical advice.

The tools stay within US law. Use them only on systems, data, and accounts you are allowed to use.

## The suite

- [Dagz-Scaffold](https://github.com/DagzTagz/Dagz-Scaffold) (MIT): inspects coding-agent work and will not treat a chat as "done."
- [vesper-bind](https://github.com/DagzTagz/vesper-bind) (Apache License 2.0): writes a local receipt that binds a hypothesis file to a Scaffold run. It does not call a model.
- [vesper-runtime](https://github.com/DagzTagz/vesper-runtime) (Apache License 2.0): a signed notebook that stays on your machine. No network.
- [dagztagz-hypothesis-engine](https://github.com/DagzTagz/dagztagz-hypothesis-engine) (Apache License 2.0): generates, checks, and sketches tests for scientific hypotheses. Dry-run first. Live mode uses your xAI account.

This profile repository holds the public face of the suite. It is community software, not an official xAI product.

## Principles

### 1. Free and open, for real

The code is MIT or Apache License 2.0. You remain free to use, copy, modify, and share it under that license.

When a tool could be misused, we add guardrails: a [RESPONSIBLE_USE.md](https://github.com/DagzTagz/Dagz-Scaffold/blob/main/RESPONSIBLE_USE.md) in each code repo, a confirmation before a live run, and a dry-run path that never calls a model. We do not lock the code down or add a field-of-use restriction that would make the license non-OSI.

Those notices are statements of intent. They do not take away the rights the license already grants. See also each repo's [DISCLAIMER.md](https://github.com/DagzTagz/Dagz-Scaffold/blob/main/DISCLAIMER.md).

### 2. Audit yourself in public

We audit our own work, publish the report, and fix what we find.

In November 2026 we published a 13-finding state-machine audit of the four code repositories. Every finding was fixed and merged. The full report is here:

https://github.com/DagzTagz/Dagz-Scaffold/blob/main/docs/audits/2026-11-state-machine-audit.md

Each repo also has its own disclosure under `docs/security/state-machine-audit-2026-11.md`, plus advisories where a finding needed one. A passing score, a verified signature, or a written receipt is not a safety certification. Leave folders a skeptic can audit.

### 3. Safety before power

Read [RESPONSIBLE_USE.md](https://github.com/DagzTagz/Dagz-Scaffold/blob/main/RESPONSIBLE_USE.md) before you run a tool for real. Intended use is defensive research, authorized testing, and education.

Prefer the free path first. `--dry-run` and the smoke tests never call a model and cost nothing.

A consequential action has to slow you down. Before a live Dagz-Scaffold persist, `harness/run.py` asks you to type `YES`, or to pass `--yes` in a script. Before a live hypothesis-engine run, the CLI asks for the same `YES`, or `-y` / `--yes`. A non-interactive session refuses live mode without that flag.

A prompt cannot fully stop a general coding agent or a language model from being misused. That residual risk is real. We document it. We do not claim a tool is harmless.

### 4. Precise and honest

No hype, and no claims we cannot back up. The docs have to match what the code does. Releases are versioned, and the history lives in each repo's `CHANGELOG.md`.

The suite is unofficial community software. It is not an xAI product. When you choose a live model path, you use your account and your provider terms. This project does not pay that bill.

A receipt is a fingerprint of files you already have, not a claim that the work is true. Hypothesis output is an experimental research aid, not established science and not a certified lab protocol.

### 5. Your life stays yours

Public repos do not hold personal data, live secrets, API keys, or live run folders. Real data stays on your machine.

vesper-runtime does not talk to the network. vesper-bind does not send your files anywhere, and its receipts leave out hypothesis text, prompts, account ids, and keys. Hypothesis-engine retrieval is local files only; there is no silent web literature scrape. Live model calls leave your machine only when you choose that path.

The tools do not phone home. There is no telemetry. Optional audit logs stay local.

### 6. Reachable humans

There is a real contact. Prefer GitHub private vulnerability reporting on the repo in question (see that repo's [SECURITY.md](https://github.com/DagzTagz/Dagz-Scaffold/blob/main/SECURITY.md), and this profile's [SECURITY.md](SECURITY.md)). If you cannot use Advisories, email **dagztagz369@proton.me**.

Do not open a public issue that contains a working exploit, a private key, or a live credential.

Keep history readable: clear commits, versioned releases, and public write-ups when we find and fix our own bugs. Disclose early.

## Law and the limits of advice

Use these tools lawfully, including under US law and the terms of any third-party service you connect. Do not use them to evade sanctions or export controls, or to access systems you are not authorized to use.

Nothing in this suite is legal advice, financial advice, or medical advice. A tracker, a receipt, or a log can help you keep your own records. It is not a substitute for a lawyer, an accountant, a clinician, or a licensed professional in your jurisdiction.

## Checklist for a new DagzTagz tool

Use this when you start a new public repo in the suite.

1. License it MIT or Apache License 2.0. Do not add a field-of-use restriction. Keep the license OSI-clean.
2. Add `RESPONSIBLE_USE.md` and `DISCLAIMER.md` as statements of intent that do not change the license. Link them from the README.
3. Add `SECURITY.md` with GitHub private vulnerability reporting and the backup email `dagztagz369@proton.me`.
4. Ship a no-network or `--dry-run` path that is the documented default for a first run.
5. Require a typed `YES` or `--yes` before any live, billed, or otherwise consequential action. Refuse that action in a non-interactive session if the flag is missing.
6. Keep user data local. Add no telemetry. Never commit personal data, secrets, API keys, or live workspace folders.
7. Write docs that match the code. Version the release and keep a changelog.
8. If the tool could be misused, add guardrails and document residual risk. Do not take the project closed-source to dodge that work.
9. Stay within US law. Say clearly when the tool is not legal, financial, or medical advice.
10. Leave folders a skeptic can audit. Keep the history clean, and stay reachable at the published contact.

Questions about this page can go in a normal GitHub issue on this repository. Anything that might be a vulnerability or a report of misuse belongs in the private channels above.
