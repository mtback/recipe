---
name: recipe-make
description: Turn one of the user's own projects — a published claude.ai artifact or a code repository — into a "recipe", a paste-ready prompt a friend can give Claude to interview them and build something like it, tailored to them. Use when the user wants to share, remix, reverse-engineer or write a reusable prompt or spec for an artifact or repo they built.
---

# Make a recipe from a project

A **recipe** is a prompt that reliably builds *something like* the owner's app, for someone else. Pasted into a new chat, it makes Claude interview the new person, write a spec with acceptance tests, wait for their yes, build, test and publish (an artifact) or build milestone by milestone (a code project). It is not a copy of the code, and it must not carry the owner's personal data.

The project is either a **published artifact** (a claude.ai link) or a **repository** (a GitHub link or a local folder). Steps 1, 2 and 6 differ between the two; everything else is shared.

The hard part is not reading the app. It is telling apart what is **core** (why the app works), what is **personal** (the owner's own answers), and what is **incidental** (leftovers of how it happened to be built). Code alone cannot tell these apart, so you read first, then ask the owner only what you could not settle.

## Ground rules

- **The project as it stands is the spine; history only annotates it.** For an artifact that is the published page; for a repository, the current code, docs and git log. Build the inventory from that, so it is complete and the same wherever you run. Conversations, source files and notes only label inventory items (where they came from, why they exist). They never add or remove items on their own: a partial history (one chat out of several) would otherwise skew the recipe toward whatever that chat was about.
- **Never copy a personal value into the recipe**, not even as a default. Names, targets, places, stores, schedules and tastes become interview questions with generic defaults.
- **Describe behaviour, not code.** "Portion = meal budget ÷ recipe kcal, kept between 0.5 and 2.0" belongs in a recipe; function names, libraries and file layouts do not. Keep real numbers.
- **Ask the owner about intent, not facts you can read.** Fewer, better questions.
- **Only the owner's own projects.** If you cannot open the artifact, or the user is not a writer on it, or the repository isn't theirs, say so and stop.
- **Read, never run.** Never install, build or execute anything from the project while making a recipe.

## Step 1 — Find the project and say what you can see

**A repository.** Clone it into an empty scratch folder (read only), or use the owner's local working copy. If both exist, compare them: uncommitted changes or untracked files in the working copy may be the newest state (ignore differences that are only line endings or file modes). Note the size (files, commits) and the date of the last commit. Then look for history:
- Claude Code transcripts for the project's folder (see `references/transcripts.md` for where they live, including on another operating system's user folder the session can reach), and which of them come after the last commit
- CLAUDE.md, specs, design notes, issues and PRs
Tell the user what you found and what you can't see, as for an artifact (below).

**An artifact:**
1. Get the artifact link. Read it with the Artifact tool (never a web fetch). If it is not found, explain the likely cause: it belongs to another account or organization, for example one built in Cowork under a different sign-in. Suggest making a copy in this account, or running the skill where the artifact lives. List the user's artifacts to help them find a copy.
2. Note its declared capabilities and its list of published files. A file named `recipe-notes.md` is the owner's build notes (see the `recipe-notes` skill): read it.
3. Look for history, and tell the user exactly what you found before going on:
   - this conversation (if the artifact was built here; it may be compacted, so prefer the raw transcript when one is on disk)
   - other transcripts for this folder (Claude Code keeps them as `.jsonl` files under `~/.claude/projects/`)
   - source files, a spec, tests
   - project files and instructions (in a project)
   Say what you cannot see, e.g. "This project has other chats I can't read. Paste their key decisions if you like; otherwise I'll ask more questions."

## Step 2 — Inventory from the project

Follow `references/inventory.md`. If you can start a fresh agent, give it only the project (the page, or the repository and its git log) and that reference: it must not see the build conversation first, or it will fill gaps from memory instead of flagging them. Otherwise do the inventory yourself before reading any history. For a large repository, map it first and give each area to its own fresh agent.

The result is a list of every feature, screen, rule, formula, threshold, data collection, model prompt and capability use, each with a bucket, a source and a confidence, plus a **leftovers list** (dead code, renamed concepts, two shapes of the same data, text that contradicts code) and a **contradictions list**.

## Step 3 — Annotate with history

Use whatever Step 1 found to label each item's **source**:

| Source | Means | In the recipe |
|---|---|---|
| owner answer | the owner chose it | becomes an interview question |
| specified | the owner's brief or instructions asked for it | stated as decided |
| assistant guess | Claude chose it during the build, never questioned | stated as a starting point, editable |
| bug fix | added after something broke | stated as a requirement, often with a test |
| proven in use | the owner says it survived real use | stated firmly |
| unknown | no evidence | ask the owner if it matters |

Only the owner can make something "proven in use". History can supply evidence (sessions after the last commit or publish show what was really used, what misfired, and what was never used), and you put that evidence to the owner. A tuned number the owner hasn't confirmed goes in the recipe as a starting point, however deliberate it looks.

Read transcripts with `references/transcripts.md`: extract the text, map the sessions, read every owner message first, then the assistant's summaries, then search for each number and open question. A number that never appears in an owner message was guessed or measured, not chosen. Leave out the owner's general working rules (the ones they apply to every project); they are not decisions about this one.

Also collect **process lessons**: things learned about building and testing, not about the app (a test browser that needs special flags, a stand-in model, a sync race found in testing). Generic ones go in the recipe's definition of done; machine-specific ones are dropped.

History settles facts, not intent: it records what the owner answered, not whether the question was the right one.

## Step 4 — Personal and owner-only data

Follow `references/privacy.md`. Produce two lists:
- **Personal values**: each becomes an interview question with a generic default and an editable setting.
- **Owner-only inputs**: features fed by data only the owner has (receipts, exports, accounts, a private list). For each, the owner chooses: describe how a new user collects it, replace it with a generic default, or drop the feature.

## Step 5 — Interview the owner

Ask a few questions at a time, each with your recommended answer so the owner can reply quickly. Ask only about:
- items you could not bucket, highest impact first, including routines built into core rules (see `references/inventory.md`)
- each leftover: "X was partly removed. Abandoned on purpose?" (default: drop it). An explicit owner answer beats this default: if an answer needs a leftover (for example a check the owner asks for exists only as dead code), revive it and say so in `recipe-sources.md`.
- each contradiction: which value is intended
- each owner-only input: describe, replace or drop
- intent behind personal answers: **"Should this be a question at all?"** When the owner's answer is a choice between structures (which meals, which day types, which tabs), the better recipe often offers every option and lets the new user configure it, instead of asking. Propose that when it applies.
- which guessed numbers have proven themselves in real use, with any evidence history gave
- each item that breaks a service's terms or risks the user's accounts: keep (with a warning), replace with a safe alternative as the default, or drop. Recommend the safe alternative.
- for a repository: whether the stack (language, frameworks, services, operating system) is part of the recipe or the new user's choice, and where it runs
- the generic default for each personal item, when the obvious one equals the owner's value (see `references/privacy.md`)
- what the app should be called in the recipe, and whether its look is part of the recipe or the new user's choice

**Follow up on answers that change structure.** When an answer makes the app more general than the original (any number of people instead of two, a meal the original never planned, an option that used to be fixed), the original has no behaviour for the new case. Ask the follow-ups now, each with a recommended answer: defaults for the new case, the rules that apply to it, and how it interacts with existing features. For a new meal, that means its default share, its own limits, and whether it shares dishes with other meals. The writer in Step 6 must not have to invent these. Anything still unsettled goes in the recipe as an assumption and is listed in the report.

Keep to about 10–15 questions, plus follow-ups. Record the answers in the classification file (Step 7).

## Step 6 — Write the recipe

Use `references/template.md` for an artifact, and `references/template-staged.md` for a repository or any project too big to build from one paste in one session: it adds an environment check, a stack decision, and milestones that each end in a working, tested state. Scale it to the app: a small artifact with no shared data gets a one-page recipe, not nine sections. Even a large app should come to about 2,500–3,500 words of app-specific text: past that, the recipe is code written out in words, and the next build has no room to turn out differently. The budget does not count the template's fixed text (the opening, the capability check, the generic technical and definition-of-done paragraphs) or the safety items below.

**Safety items are never cut to fit.** Keep every one the app touches, even when over budget:
- an interview question about allergies, intolerances and diets, feeding the avoid list
- the notice that avoid matching is by name and is **not an allergy guarantee**, shown in the app
- minimum and warning thresholds on health targets (for example refusing a calorie target that is too low), and "do not give medical advice"
- anything else protecting the user's health, money, privacy or data: spending limits, confirmations before irreversible actions, escaping user and model text
If the original app lacks one of these but clearly needs it, add it and list it in the report.

**What to include:** rules, formulas and the numbers they use; checks on model output, and whether each rejects or warns; behaviour that fixes a bug or a bad result (oddly specific exceptions are usually these); and screens described by what they show and let the user do.
**What to leave out,** unless it fixes a bug: pixel sizes and breakpoints, character limits, timings and debounces, exact copy, matching and parsing details, field lists that follow from a described behaviour, and anything the capability or design skills already cover.

The recipe:
- opens with a capability check built from the declared capabilities (naming any skills as "if available, otherwise the Artifact tool's own guides", since skill names differ between accounts), then a time and usage-cost estimate (judge it from the app's size: model calls, generated data, tests and milestones add the most)
- asks the new user about 12 questions, every one with a generic default and accepting "keep default", and says every answer becomes an editable setting, never a hard-coded value
- states core rules first, then the decided spec, with real numbers
- marks assistant guesses as starting points
- turns bug fixes and generic process lessons into requirements and tests
- includes data export and import (and lists the `downloads` capability it needs in the capability check), and a "Changing it later" section (keep data, migrate instead of resetting, keep a changelog)
- ends with the definition of done

Then reread it as the new user would: could Claude build this without the owner's app or history? Is any personal value left? Is every safety item from the inventory still there?

**Last round for gaps.** While writing, keep a list of everything you had to guess. Before handing over, sort it: guesses that change how the app behaves (a default, a limit, what happens in a case the original never had, whether a rule rejects or warns) go back to the owner as one short round of 3–5 questions, each with your recommended answer. Revise the recipe with the answers. The other guesses stay in the recipe as assumptions (editable in Settings) and are listed in the report. Ask this round yourself; if a fresh agent wrote the draft, it returns the list instead of guessing silently.

## Step 7 — Hand over

Save two files and show the user both paths:
- `recipe.md` (the recipe, ready to paste).
- `recipe-sources.md` (the classification: every item with bucket, source and owner answers, plus the list of what was removed for privacy). Record the recipe's version here (v1, bumped on every update) so run-log entries can refer to it. It contains private reasoning: it is for the owner and the next update, never for sharing. On a later run, read it first and ask only about new or changed items.

Show the owner the privacy removal list and ask them to confirm nothing personal is left. Offer to publish the recipe as a page they can send.

Report plainly: which sources you used, what you could not see, how many items came from guesses, the defaults the owner has not confirmed, any safety items you added, and any bugs or contradictions found in the app itself (offer to fix those separately).

## Step 8 — Optional test build

Only if the owner asks: it costs a full build. In a fresh agent or worktree, run the recipe, answering "keep default" to every question. Inventory the result the same way as Step 2 and compare with the original: missing, extra and changed items. Fix gaps in the recipe, not in the test build, and never publish the test build. For a staged recipe, a test build of the first milestone or two is usually enough to show whether the spec and milestone plan hold up. Never connect a test build to real accounts or services.

**Run log.** After every test build, and whenever the owner reports a run by them or someone else, append an entry to `recipe-runlog.md` beside `recipe.md` (create it if missing). Ask the owner for any field you can't see. One entry per run:

```
## <YYYY-MM-DD> run <n>
- Recipe version: v<n>
- Model: <model name>
- Run by: <owner / tester / test build>; cold (fresh chat, nothing but the recipe): yes/no
- Follow-ups needed: <count and kind, e.g. "2x yes to continue", "1 bug report">
- Acceptance tests: <pass / fail per test>
- What broke: <short, or "nothing">
- Change made: <to the recipe, to recipe-make, or none>
```

The log holds no personal data: describe what broke by kind, as in `recipe-notes`. When a failure comes from how recipe-make wrote the recipe, not from this one recipe, say so in the entry so the skill can be fixed.
