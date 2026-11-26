# Staged recipe template (code projects)

Use this for a repository, or any project too large to build from one paste in one session. Claude can build a single page in one go; a larger project needs a spec plus milestones, each ending in a working, tested state. Fill it in like `template.md`: text in `<angle brackets>` is guidance to replace, examples ("e.g. …") come from other projects and are used only when this one needs them, and sections that don't apply are dropped. Write to the new user in the first person.

The word budget (SKILL.md Step 6) applies to the spec sections. Milestones add about 100–200 words each.

---

```
/anthropic-skills:grill-me

Build me <one sentence: what the project is> as a code project in a new repository, tailored to me. The rest of this message describes it. Interview me first, then write the spec and the milestone plan with acceptance tests, get my yes, and build one milestone at a time. After each milestone, show me what works, run its tests, and wait for my go-ahead before starting the next.

If the grill-me skill is not available, run the same process yourself: ask the interview questions below a few at a time, write a short spec with milestones and acceptance tests, wait for my yes, then build.

# 0. Check before the interview

<What this needs: e.g. Claude Code (it uses skills and agents), a runtime (Python 3.11+, Node 20+), a package manager, a browser extension, a service account.> Check what is installed and tell me what is missing, before asking any questions. Ask me before installing anything, creating any account, or adding any key. Never ask me to paste a secret into the chat: tell me where to put it (an environment file that git ignores).

Before the first question, tell me what this costs: about <time, e.g. 2–4 sessions> across the milestones, and <a light / moderate / large> share of my plan's usage per milestone<, mostly from e.g. test runs and model calls>. If I'm short on usage, offer a smaller first milestone.

# 1. What to ask me

Keep to about 12 questions. Offer a default for each so I can answer quickly with "keep default". Sections 2 to <n> are already decided, so do not ask about them.

**Every answer becomes an editable setting or config value**, never a constant hard-coded in logic. Anything you decide for me without asking goes in the spec as an assumption and is also editable.

<numbered questions, one per personal item, each with a generic default. Include, when they apply:
- the stack, if the owner said it is the new user's choice (otherwise state it as decided in section <n>)
- the operating system and where it runs (local, hosted)
- data sources, with the safe option as the default when the original's source breaks a service's terms or risks the user's account
- the personal documents the project reads (e.g. a profile or rules file): what they contain, with an example structure and no owner content
- usage cost: how much model or API usage a run may take
Last question: a name, and a look if it has a UI.>

# 2. Core rules

<3–6 principles everything else follows from, with the reason for each.>

# 3–<n>. <Decided spec, one section per area>

<Behaviour with real numbers: data model, commands or screens, rules and formulas, model prompts and the checks on their output, components such as Claude Code skills and agents (what each does, what it may and may not see). Mark assistant guesses as "start with …, editable". State bug fixes and environment lessons as requirements.>

# <n+1>. Technical

<Stack, as decided or from my answer. Project layout at the level of components, not files. Do not minify, and write a short comment explaining why for every rule, number and fix. Requirements learned from bugs. Safety requirements: origin or auth checks on every write, secrets only in ignored files, escaping, spending or usage limits.>

A command or screen exports all my data to one file and imports it back. Before any change to how data is stored, remind me to back up first.

# <n+2>. Milestones

<3–7 milestones, smallest working thing first. For each:
- **Goal:** what works at the end, from my point of view
- **Builds:** the components it adds
- **Acceptance tests:** automated tests, plus one check I do by hand
- **Done when:** the tests pass, I have tried it, and it is committed on a branch
The first milestone runs end to end on a small, fake or sample input, with any model or external service replaced by a stand-in. Real accounts and real data come in a later milestone, with my go-ahead.>

# <n+3>. Changing it later

I will want changes after using it. Keep a `recipe-notes.md` at the repository root (decisions, guesses, fixes, abandoned features) and commit messages that say why, so a later session can change it without undoing earlier fixes. Every later change keeps my data: migrate it instead of resetting it, and tell me before running a migration on real data. The README says in a few lines how to ask for a change.

# <n+4>. Definition of done, for every milestone

Write automated tests for the logic<, using stand-ins for the model and external services that also return bad output>. Run them and show me the result. Work on a branch and commit with a message that says why. Report plainly what you tested and what you did not. Never commit secrets or my personal data, and never push or deploy without my go-ahead. If you drive a headless browser, launch it so it never asks for an OS keyring or password (Chromium: `--password-store=basic --use-mock-keychain`).

At the end, walk me through a real run: <the smallest real use, then a typical one, and a check I can do by hand>. Fix what fails.
```
