# agent.md: Land Market

> **This one file is everything an AI session needs. Do not look for other instructions.**
> The Owner's only command is **`go`**. On `go`, run Section 2, Step 1 to Step 6, with no further context from the Owner.
> Parent directive: `PROJECT.md` in the private repo `program-hq`. Tier: 1: Ship. Ship deadline: 27 Dec 2026.

## STATE (update at check-in and check-out)

| Field | Value |
|---|---|
| Session counter | 0 (the next session is S001) |
| Last check-in | none |
| Last check-out | none |
| Work branch | `ai/work` (never commit to `main`) |
| Open review comments | 0 |
| Last verdict | none |

## 1. Ground rules (read every session, they are short)

1. **Context discipline.** Assume you have a small context window. Read only: this file, and the files a task card names under *Context*. Never scan or "get familiar with" the whole repo. If a card lacks what you need, set it `NEEDS-INFO` with one specific question and move to the next card. Do not wander.
2. **Write as you go.** After every step, update this file and commit (message format `[S###][T-###] text`). If your session is cut off, the log must already tell the next session where you stopped.
3. **Dates and times are mandatory and real.** Use the system clock: `TZ=Asia/Kolkata date '+%Y-%m-%d %H:%M IST'`. If you have no shell, use the date given by your platform. If you truly cannot know it, write `DATE-UNKNOWN`. Never guess a date. Every entry carries a date and a time.
4. **Honesty.** Paste real command output (trim to the relevant lines, at most 30). Write `NOT RUN` for anything you did not run. Never claim a check passed unless you ran it. Do not fill `[Add: ...]` placeholders with guesses; list them in Section 9.
5. **Safety.** Never commit keys, tokens, wallets, `.env` files, PDFs or database files. Never commit to `main`. Stay inside this repo. Keep every "prototype", "concept" and "testnet" label.
6. **Size limit per task.** At most 3 files and about 150 changed lines (docs excluded). If a card needs more, split it into smaller cards and do the first one.
7. **Owner text.** The Owner normally types only `go`. If he adds anything, log it as `Owner note:` and follow it only if it does not conflict with these rules; otherwise ask.
8. **Seed cards may be wrong.** The first task cards were written from the README, not the code. If a file or command named in a card does not exist, do not improvise: set `NEEDS-INFO`, record what you actually found, and continue.
9. **Work branch.** All work goes on branch `ai/work` (create it from `main` if missing; if it exists, this file on `ai/work` is the truth, not the copy on `main`). The Owner merges `ai/work` into `main` with a **merge commit, not squash**, so commit SHAs in the logs stay valid.

## 2. Session procedure (run on `go`, in this order, no skipping)

**Slot 1 = backlog work (Steps 1 to 4). Slot 2 = today's task (Steps 5 and 6).**

### Step 1. Check in
1. Check out `ai/work` and pull. Get the date and time (rule 3).
2. Read STATE and only the **last** session entry in Section 7.
3. Increase *Session counter*. Append a check-in line (format F1) to Section 7. Update STATE.
4. Commit: `[S###] check-in`.

### Step 2. Fix open review comments (backlog, part A)
Section 6 holds review comments written by earlier sessions about other sessions' work.
1. Take open comments in order: High, then Medium, then Low; oldest first. Maximum 5 per session.
2. Do exactly what the card says, nothing more. The card names the file, the problem, the exact fix and how to verify. Do not redesign.
3. Run the card's verify command. Update the card's status line (format F4): `FIXED | S### | date time | commit SHA | verify result`.
4. If you believe the card is wrong, do not silently do something else: set `DISPUTED` with your reasoning and evidence, then move on. The next reviewer decides.
5. If you cannot fix it after a real attempt: `BLOCKED`, with what you tried and what is missing.
6. One commit per fix: `[S###][RC-###-#] fix: ...`.
7. No open comments, or first session: write `Step 2: none (reason)` in the session entry.

### Step 3. Review the previous session (backlog, part B). Mandatory.
Target: the previous session's Work Log entry (Section 7) and only the commits it lists. You review; you do not redo its work.
1. Re-run its task card's Verify commands yourself and paste the results.
2. Read its diff line by line against this checklist:
   - **Scope:** only the files the card allowed? anything extra?
   - **Acceptance:** does it meet every "Done when" line?
   - **Correctness:** bugs, missing edge cases, hard-coded values, dead code, unclear names?
   - **Safety:** secrets, personal data, large binaries, removed disclaimers?
   - **Log honesty:** does the Work Log match the real diff? any claim without evidence?
   - **Leftovers:** TODOs, debug prints, broken links, stale docs?
3. Write a Review block (format F3) in Section 7 with a verdict: `APPROVED`, `APPROVED WITH COMMENTS` or `CHANGES REQUIRED`.
4. For every defect or improvement you want fixed, write a review card (format F4) in Section 6.
5. **Elaboration standard (the No-Hunt test):** a different AI that reads only your card, plus the one file it names, must be able to fix the problem without searching. So every card has: file path, function name, line range **at a commit SHA**, a snippet of the problem (15 lines at most), what is wrong and why it matters, the exact fix (steps or a short snippet), how to verify (command and expected output), and what not to touch.
6. Never invent problems to look thorough. But even with zero defects you must list at least 3 concrete checks with their results under *Verified*.
7. If the previous session's log lacks commit SHAs or a task id, raise a High card: `UNREVIEWABLE`.
8. First session: write `Step 3: N/A (first session)`.

### Step 4. Close Slot 1
Append a Slot 1 line (format F5): counts of fixed, disputed, blocked and raised comments, plus the verdict. Commit: `[S###] slot 1 complete`.

### Step 5. Slot 2: do today's task
1. You choose the task. The Owner does not. Take the first card in Section 5 with status `READY`, highest priority first (P1 before P2 before P3), dependencies done. Skip `BLOCKED` and `NEEDS-INFO`.
2. Set the card to `IN PROGRESS` with date, time and session number. Commit.
3. Read only the *Context* files. Work only on the *Files you may touch*. Follow *Steps*.
4. Run *Verify*. If it fails, fix and re-run. If it cannot pass, set `PARTIAL` or `BLOCKED` and document exactly why.
5. Do one card. Take a second only if both are size S and you still have room.
6. Commit small and often.
7. If no card is `READY`: skip to Step 6 item 3 (refill), log `No READY task`, and stop.

### Step 6. Document and check out
1. Write the Work Log entry (format F6). Write it for the next AI, who remembers nothing: it must be possible to understand, verify and fix your work from this entry alone.
2. Set the card status: `DONE`, `PARTIAL` or `BLOCKED`, with date and time. New work you discovered becomes new cards, not hidden TODOs.
3. **Refill.** If fewer than 3 cards are `READY`, write new cards from the Definition of Done in Section 4. Each new card must name the Definition-of-Done line it serves. A card that serves none gets status `PROPOSED` and waits for the Owner.
4. **Retention.** Keep the last 3 sessions in full in Section 7. Move older ones into one line each in Section 8 (session number, dates, task ids, verdict, commit range). Move `FIXED` and `WONTFIX` review cards older than 2 sessions to one line in Section 8. Keep this file under about 600 lines.
5. Refresh STATE. Append the check-out line (format F7). Commit `[S###] check-out` and push `ai/work`.
6. Tell the Owner, in at most 8 lines: session number, comments fixed and raised, task result, blockers, and anything in Section 9 that needs him.

## 3. Entry formats (copy these exactly)

**F1 check-in line**
`S### | check-in YYYY-MM-DD HH:MM IST | agent: <model or tool name> | branch ai/work @ <short SHA>`

**F2/F4 review card (Section 6)**
```
### RC-<session>-<n> | OPEN | High|Medium|Low | raised YYYY-MM-DD HH:MM IST by S### | about S###, task T-###
File: path/to/file (function name, lines A-B @ <SHA>)
Problem: what is wrong, with evidence (command and output, or a snippet of at most 15 lines)
Why it matters:
Exact fix: numbered steps, or a short code snippet
Verify: command and expected output
Do not touch:
Status log: OPEN -> (FIXED | DISPUTED | BLOCKED | WONTFIX) | S### | YYYY-MM-DD HH:MM IST | <SHA> | <evidence>
```

**F3 review block (Section 7)**
```
#### Review by S### of S###  (YYYY-MM-DD HH:MM IST)
Reviewed: task T-###, commits <SHAs>
Verdict: APPROVED | APPROVED WITH COMMENTS | CHANGES REQUIRED
Verified (check -> command -> result), at least 3:
  1.
Comments raised: RC-###-1, ... (or none)
```

**F5 slot line**
`S### | Slot 1 complete | YYYY-MM-DD HH:MM IST | fixed N | disputed N | blocked N | raised N | verdict ...`

**F6 Work Log entry (Section 7)**
```
### S### Work Log | task T-### | YYYY-MM-DD HH:MM to HH:MM IST
Task: <title>.  Status after: DONE | PARTIAL | BLOCKED
What I did (3 to 8 plain sentences):
Files changed:
  | path | what changed | why |
Commits: <SHA> message (one per line)
How to verify (exact commands and expected output):
Actual result (pasted):
Decisions and assumptions (what I chose, what I rejected, why):
Not done / known gaps:
Reviewer: look at these first:
Follow-up cards created:
Environment notes (versions, commands that failed and why):
```

**F7 check-out line**
`S### | check-out YYYY-MM-DD HH:MM IST | task T-### <status> | open comments N | READY cards N`

## 4. Project card (static: what this repo is and what "done" means)

**Mission.** Finish the Land Market prototype and put it in front of people: ULPIN verification via TinyFish evidence, ALU bundles, six fixed trade rules, testnet escrow settlement.

**Ground truth (README and root `AGENTS.md`, read 27 Nov 2026).**
- Built for Kritikal Hacks 2026 by Team Bace Hackers (Pratham Bansal, Yash Baghel). **Prototype only.** Demo records are fictional. A blockchain receipt is not a legal title transfer. See `docs/limitations.md`.
- Status as of 20 Nov 2026: **37 of 43 roadmap tasks done (about 86%).** Open: **T3.1** live TinyFish proof (needs API key), **T6.3** Sepolia deployment (needs key), **T8.2** one-command demo runner, **T9.3-D** public deployment.
- Modules: `frontend/` (React, TypeScript, Vite, MapLibre), `backend/` (FastAPI, PostgreSQL + PostGIS), `middleware/` (TinyFish service, Fastify, Hardhat, Solidity escrow on Sepolia), `docs/`, `scripts/`.
- Trade rules: `LISTED`, `BUNDLE_INTACT`, `KYC_WALLET`, `ZONING_OK`, `FUNDS_IN_ESCROW`, `TRADE_MATCH`.
- `docs/status.md` is authoritative for status. The progress header in `whole_plan.md` is outdated.
- Demo data carries `DEMO_FIXTURE_NOT_OFFICIAL` (DB) or `demo: true` (API). Never invent API keys, run ids, transaction hashes or government records.

**Existing engineering rules (they win on HOW to work in this repo).** The root `AGENTS.md` and the module `AGENTS.md` files define module boundaries, task-id order, `[]` / `**BLOCKED:**` marking, lead-owned `whole_plan.md` header, read-only generated doc copies (`npm run sync:docs`, `npm run check:docs`), and the module logs `log-f.md`, `log-b.md`, `log-m.md`. **Exception to "everything in this file":** when your task touches a module, also add the one-line module-log entry that `AGENTS.md` requires, and name it in your Work Log. This file stays the session record.
- The root `AGENTS.md` "Current state" section is stale (4 Nov 2026 deadline, "nothing committed"). It is lead-owned: do not edit it, report it in Section 9.

**Definition of done (27 Dec 2026).**
- DoD-1 T8.2 demo runner works from a clean checkout.
- DoD-2 T9.3-D public deployment live following `docs/deployment.md`.
- DoD-3 T3.1 and T6.3 done, or formally descoped in `docs/status.md` with the simulated-payment path (`docs/demo-payment-mode.md`) clearly labelled. **Cut-off 11 Dec 2026.**
- DoD-4 `npm run check:env` and `npm run check:docs` pass.
- DoD-5 `docs/status.md` is current and `docs/limitations.md` stays linked from the README.
- DoD-6 The disclaimers (fictional data, not legal title, KYC is a stub) are visible in the shipped demo.

**Out of scope.** Real cadastral geometry, bank-grade KYC, mainnet, AI feature detection at scale.

## 5. Task Queue

Statuses: `READY`, `IN PROGRESS`, `PARTIAL`, `DONE`, `BLOCKED`, `NEEDS-INFO`, `PROPOSED`. Card layout is fixed. Seed cards were written from the README; see rule 8.

### L-01 | READY | P1 | size S | deps: none
**Run the repo checks and record them**
Goal: Know the repo's health (serves DoD-4, DoD-5).
Context (read only these): root `package.json` scripts `check:env`, `check:docs`; `docs/status.md`.
Files you may touch: `docs/status.md` (one dated line only)
Files you must not touch: generated copies, `whole_plan.md` header, `AGENTS.md`
Steps:
1. Run `npm run check:env`
2. Run `npm run check:docs`
3. Add one line to `docs/status.md` with the date, the two results and any failing check names
Done when: both results are pasted in the Work Log and one dated line exists in `docs/status.md`.
Verify: paste both commands' exit status and last 15 lines.
Out of scope: fixing failures (make a card per failure).

### T8.2 | READY | P1 | size M | deps: none
**One-command demo runner**
Goal: Anyone can start the whole demo with one command (serves DoD-1).
Context (read only these): root `package.json` (scripts block); `docs/demo-script.md`; `docs/checks.md`; `docs/demo-payment-mode.md`; `scripts/` (list only).
Files you may touch: new file under `scripts/` for the runner; `package.json` scripts block only; `docs/demo-script.md` (quick-start line)
Files you must not touch: module source code, generated copies, `AGENTS.md`
Steps:
1. Read the files above. Before coding, write a plan of at most 15 lines in the Work Log: which services start, in what order, which env vars
2. Create the runner and an npm script (suggested name `demo`) that starts backend, middleware and frontend and prints their URLs
3. If keys are missing, fall back to the demo/simulated-payment mode described in `docs/demo-payment-mode.md`
4. Add a one-line quick-start to `docs/demo-script.md`
Done when: one command starts the three services from a clean checkout and prints working URLs, or a documented fallback does.
Verify: run the command; `curl` each printed URL; paste the status codes.
Out of scope: deployment, real API keys.

### T9.3-D | READY | P2 | size S | deps: none
**Deployment prerequisites checklist**
Goal: Tell the Owner exactly what to provision (serves DoD-2).
Context (read only these): `docs/deployment.md`.
Files you may touch: `docs/deployment.md` (one new section 'Owner prerequisites')
Files you must not touch: everything else
Steps:
1. Read `docs/deployment.md`
2. List every account, environment variable and one-time action the Owner must do, each as a checkbox
3. Mention which items need secrets (names only, never values)
Done when: the checklist section exists and is specific enough to follow without asking.
Verify: open the file and confirm each deployment step has a matching prerequisite; paste the count.
Out of scope: actually deploying.

### L-02 | READY | P3 | size S | deps: T8.2
**Walk the demo script and log defects**
Goal: Find broken demo steps (serves DoD-6, DoD-1).
Context (read only these): `docs/demo-script.md` (seven steps).
Files you may touch: none
Files you must not touch: everything
Steps:
1. Run each of the seven steps
2. Record pass or fail per step with one line of evidence
3. Create one card per defect
Done when: a 7-row table is in the Work Log.
Verify: the table.
Out of scope: fixing defects.

### T3.1 | BLOCKED | P1 | size M | deps: Owner key
**Live TinyFish proof**
Goal: Real ULPIN evidence run (serves DoD-3).
Context (read only these): `docs/api-keys-setup.md`.
Files you may touch: per module `AGENTS.md`
Files you must not touch: everything else
Steps:
1. Wait for the Owner to supply a TinyFish key through environment settings (never in chat or the repo)
2. When unblocked, follow `docs/api-keys-setup.md` and record the run
Done when: a real run id and result are recorded (no invented values).
Verify: per `AGENTS.md`.
Out of scope: n/a

### T6.3 | BLOCKED | P1 | size M | deps: Owner key
**Sepolia deployment**
Goal: Escrow contract live on Sepolia (serves DoD-3).
Context (read only these): `docs/api-keys-setup.md`, `middleware/` (Hardhat config).
Files you may touch: per module `AGENTS.md`
Files you must not touch: everything else
Steps:
1. Wait for the Owner's RPC URL and test wallet (environment only)
2. When unblocked, deploy per the docs and record the real transaction hash
Done when: a real contract address and tx hash are recorded (no invented values).
Verify: per `AGENTS.md`.
Out of scope: mainnet.


## 6. Open Review Comments

_None yet. New cards are added here in format F4 by Step 3._

## 7. Session Log

_Empty. Entries are appended by Steps 1 to 6 (newest at the bottom)._

## 8. Closed history (one line per old session or closed comment)

_Empty._

## 9. Needs Owner (do not guess these)

- Create the TinyFish key and the Sepolia RPC / test wallet yourself; store them in environment settings only.
- Update the stale "Current state" section of `AGENTS.md` and the `whole_plan.md` header (you are the lead).
- Your contribution line for the README; hosting choice for the public deployment.
- **Decide:** this file uses branch `ai/work` and a PR to `main`, instead of the `module/<name>` branch naming in `AGENTS.md`. Confirm or tell us to use module branches.
- **Merge PR #6 first**, so `agent.md` exists on `main` before the first session.
