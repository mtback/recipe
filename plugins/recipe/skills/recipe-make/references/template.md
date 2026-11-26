# Recipe template

Fill this in. Text in `<angle brackets>` is guidance to replace; everything else is a proven structure to keep, adjusted to the app. Drop sections that don't apply. Examples inside guidance ("e.g. …") show the kind of thing meant. They come from other apps, so include one only when the inventory shows this app needs it. Write to the new user in the first person ("Build me…", "ask me…"), as they will paste it.

---

```
/anthropic-skills:grill-me

Build me <one sentence: what the app is> as a claude.ai Artifact, tailored to me<, and my household / team>. The rest of this message describes the app. Interview me first, then write the spec, get my yes, build, and check the result against the spec.

If the grill-me skill is not available, run the same process yourself: ask the interview questions below a few at a time, write a short spec with acceptance tests, wait for my yes, then build.

# 0. Check before the interview

The app needs Artifact publishing<, plus these runtime capabilities: `db` (shared database), `sample` (the page calls Claude), `downloads` (Export saves a file), …>.<If the app fetches anything from outside sites at build time (a public database, a dataset): say the site may be blocked by the network allowlist, and which fallback is then the normal path.> Load the `artifact-capabilities` and `artifact-design` skills if they are available; otherwise read the Artifact tool's own capability docs and design guide. If the Artifact tool or any of these capabilities is missing, stop now and tell me, before asking any questions. Where those skills or guides disagree with an API detail in this message, follow them.

Before the first question, tell me what this costs: building it takes about <time, e.g. 20–40 minutes> of back and forth and <a light / moderate / large> share of my plan's usage<, mostly from e.g. the tests and the generated data tables>. Expect to confirm a few steps along the way. If I say I'm short on usage, offer to drop the most expensive part first.

# 1. What to ask me

Keep to about 12 questions. Offer a default for each so I can answer quickly with "keep default". Sections 2 to <n> are already decided, so do not ask about them.

**Every answer becomes an editable default in Settings** (a field, slider, toggle or list), never a constant hard-coded in logic. Anything you decide for me without asking goes in the spec as an assumption and is also editable in Settings.

<numbered questions, one per personal item, each with a generic default in parentheses. Prefer offering every structural option and asking how to configure it over asking which structure to build. Last question: a name and a visual mood, where "you pick" is a valid answer. If the app deals with food, health or anything the user's body reacts to, one question is always about allergies, intolerances and diets, treated as "always avoid" entries, with the notice that matching is by name and is not an allergy guarantee. Safety questions never merge into a broader "tastes" question.>

# 2. Core rules

<3–6 principles everything else follows from, stated as rules with the reason. E.g. who does the arithmetic, what beats what, warnings versus rejections, the case that must feel normal.>

# 3–<n>. <Decided spec, one section per area>

<Behaviour with real numbers: data and formulas, model calls and the checks on their output (reject versus warn), the main workflow, learning, screens, sharing. Mark assistant guesses as "start with …, editable". State bug fixes as requirements.>

# <n+1>. Technical

One self-contained page, published privately<, capabilities `{…}`>. Develop as separate source files built into a single HTML file: pure logic with no DOM or network (random choices use an injected generator), <model calls with `sample` injected,> UI and state, styles<, data tables>. Do not minify, and write a short comment explaining why for every rule, number and fix.

Settings has an export that saves all my data to one file (this needs the `downloads` capability; list it in section 0), and an import that restores it. Before any change that alters how data is stored, remind me to export first.

<Data collections, sync rules, failure banners, mobile first with 44px tap targets, dark mode, all model and user text escaped. Requirements learned from bugs. E.g. for apps with shared data that the page writes while snapshots arrive: keep unconfirmed local writes on top of incoming snapshots.>

<If several people use it: how each person is identified, and what each sees.>

# <n+2>. Changing it later

I will want changes after using it for a while. Make that safe:
- Settings has a short "Changing this app" note: open the artifact's chat (or a new one with the published link), and say what to change, adding "keep my data".
- Every later change keeps my saved data. If a change alters how data is stored, migrate the existing data instead of resetting it, and tell me before publishing.
- Keep a short changelog with the page (what changed and why), so later changes don't undo earlier fixes.

# <n+3>. Definition of done

Write automated tests for the pure logic<and the pipeline, using a stand-in model that also returns bad output>. Check Node first, and ask me before installing anything. The tests must cover at least:
<the acceptance cases that matter most, including the normal small case and the edge cases from bug fixes>

Run the page locally<with the stand-in> and click through every screen at phone and desktop widths. If you drive a headless browser, launch it so it never asks for an OS keyring or password (Chromium: `--password-store=basic --use-mock-keychain`). Never publish the stand-in. Then publish, and give me the link.

<The stand-in cannot prove real model quality or real sync,> so report plainly what you tested and what you did not. Then walk me through a live test: <the smallest real use, then a typical one, and a check I can do by hand>. <If more than one person uses it: tell me how to share the artifact with edit access, and have the second person make a change to confirm sync.> Fix what fails.
```
