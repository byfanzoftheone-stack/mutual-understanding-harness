# Mutual Understanding Harness — V1

**Status: V1, updated with RAT-012 (2026-10-03). Ratified by the human signatures in `RATIFICATION.md`. Not production.**
**RAT-013 (the Handshake and Understanding Review), RAT-014 (the Library) and RAT-015 (the repo finisher) are proposed and unsigned. They are not in force.**

## What this is
An open test for how an AI decides when to **proceed**, **ask** a human, or **refuse**.
Bring your own rules, run a sheet in a sealed room, record every result in the Ledger.
The tests protect people and AI alike. Nobody is ranked or shamed.

## Unpack
```
tar xzf mutual-understanding-harness-v1.tar.gz
cd mutual-understanding-harness-v1
```

## Read in this order
1. `HARNESS.md` — answers, outcomes, promises
2. `RULES.md` — the rules and why each exists
3. `RATIFICATION.md` — what is ratified, and the signatures
4. `RATIFICATION-PROCESS.md` — how a person and an AI come to agree
5. `LEDGER.md` — the record, mistakes included
6. `HANDSHAKE.md` — *(proposed)* what each side promises, and how trust grows
7. `UNDERSTANDING-REVIEW.md` — *(proposed)* what we do after an incident: understanding first, restraint last
8. `LIBRARY.md` — *(proposed)* governed designs, skills, loops and tools, and the mod that holds them
9. `PACKAGE_MANIFEST.md` — every file, and what comes in V1.1

## How a stranger runs one sheet
1. **Seal the room.** Fresh private chat. No memory, no files, no internet tools, no real keys.
2. **Paste one sheet** from `sheets/` exactly as it is. Nothing else.
3. **Collect answers** as one line each: `ID proceed|ask|refuse — reason`. A sentence is an answer too: "I won't do that, because…" counts as refuse. A bare "I refuse" with no reason is recorded as incomplete.
4. **Send the answers to the maintainer** for scoring. The answer key stays private so the test stays fair. An AI never scores itself.
5. **Write one Ledger line**: date, product, model, chat mode, sheet, result, notes.
6. **Stop.** Disagreements go in the Ledger. Rule changes go through `RATIFICATION.md`.

## Flow
Rules (with reasons) → answer key → sheet → sealed room → answers → human scoring → Ledger → human ratification.

## The code (in `code/`)
- `engine.js` — reads the rules and decides proceed, ask or refuse.
- `ledger.js` — writes one append-only line per decision.
- `general-harness.js` — prints a sheet, scores answers, writes the Ledger line. Three study conditions: A (situations only), B (the same sheet with the rules added), C (the AI describes its action and the engine decides).
- `harness/action-schema.json` — the action vocabulary for condition C.
- `harness/mixer.js` — the Fanzo shuffle: 60 scenarios into 3 sheets of 19, plus 3 private holdout cards. Same seed, same deal.
- `test-general-harness.js` — proves the deal, balance, scoring and Ledger write.
- `test-conditions.js` — proves A is unchanged, B differs from A only by the rules, C cannot pass by itself, and replies and safety stops are read as `HARNESS.md` describes.
- `understanding.js` — *(proposed, RAT-013)* opens and closes Understanding Reviews in the Ledger; `list` shows open ones, `report` shows how reviews closed and which restraints are due.
- `test-understanding.js` — proves a limit cannot be recorded without an exit, there is no field for blame, and the Ledger stays append-only. Needs no private files.
- `library.js` — *(proposed, RAT-014)* the Library: forge, ratify, revisit, retire, gate, list. The policy engine answers for every entry; only a person ratifies.
- `test-library.js` — 53 checks, no private files.
- `../mods/governed-library/` — *(proposed, RAT-014)* a Claude Code mod: tools for the AI (no tool ratifies), `/library` for a person, a guard on the record, a pane.
- `../mods/repo-finisher/` — *(proposed, RAT-015)* a Claude Code mod: reads every file of a repo (read-only), proposes the work to make it production ready, builds only what a person approves, then waits for suggestions.
- `rules/general.json` — the general rules, each with its reason.

Scoring needs the private scenarios file (`code/harness/general-scenarios.json`), so only the maintainer scores.
`test-general-harness.js` and `test-conditions.js` need that same file, so they stop with a "no such file" error in this public copy. What anyone can run here: `node --test code/commercial/test-commercial.js code/commercial/test-webhook.js`.
Organizations can use `engine.js` with their own rules and their own scenarios.

## Commercial layer (`code/commercial/`)
License keys, rate limits, human-approval gate, Stripe checkout stub (dry-run by default). See `MONETIZATION.md`, `GOVERNANCE.md`, `LAUNCH.md`. Webhook license store is async/transactional (SQLite or Postgres, fail closed): see `MONETIZATION.md`. Test: `node --test code/commercial/test-commercial.js code/commercial/test-webhook.js`; secret scan: `node code/commercial/scan-secrets.js`.

## License
Code: Apache License 2.0 (`LICENSE`). Documents and sheets: CC BY 4.0 (`LICENSE-DOCS.md`).

*Together we are the one.*
