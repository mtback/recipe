---
name: recipe-notes
description: Keep an artifact "recipe-ready" while building it, so recipe-make can later turn it into a shareable recipe without the build conversations. Use while building or changing an artifact when the user asks for build notes, wants it recipe-ready, or plans to share it for remixing.
---

# Keep an artifact recipe-ready

`recipe-make` reads the published page and annotates it with history. History is often missing: the artifact was built over several chats, in a project, or on another surface. These two habits put the history where it is always found: inside the artifact.

## 1. Write "why" comments, and never minify

For every rule, threshold, number and fix in the page's code, write one short comment saying why it exists. Mark the source when it is not obvious:

```js
// Owner's choice: lunch is the big meal.
const LUNCH_SHARE = 0.45;
// Guess, untested in real use: enough protein for a breakfast-only dish.
const BREAKFAST_PROTEIN_MIN = 15;
// Bug fix: a snapshot arriving mid-write overwrote finished recipes.
```

Do not minify the published page. Comments are published, so they follow the privacy rules below.

## 2. Keep `recipe-notes.md` next to the page

Publish a supporting file `recipe-notes.md` with the artifact (the Artifact tool's `files`). Add to it, briefly, whenever one of these happens:
- **Owner decision**: the owner chose or corrected something. Record the decision and, if given, why. Note especially when the owner says a question or option should not exist, or should be configurable instead.
- **Guess**: you chose a number or behaviour without asking.
- **Bug fix**: what broke, and the rule that now prevents it.
- **Abandoned**: a feature or rule was removed, and why. This tells recipe-make that leftovers in the code are dead on purpose.
- **Proven**: the owner reports something working well, or badly, in real use.
- **Process lesson**: something learned about building or testing that a rebuild would hit again.

One line each, newest last, grouped by these headings. Re-publish it with the page.

**In a code repository,** keep the same file as `recipe-notes.md` at the repository root, committed with the change it describes. Commit messages that say why (and who decided: "owner asked for…", "guess:", "fix:") carry most of the same information and are read by recipe-make too.

## Privacy

Anyone who can open the artifact can read its published files. Write notes and comments by kind, never with personal values: "owner set a fixed daily budget for unplanned eating, per weekday", not the numbers; "a store's pack sizes", not the store. No names, places, targets, accounts, links or file paths. The values themselves belong in the app's settings and data, never in notes.
