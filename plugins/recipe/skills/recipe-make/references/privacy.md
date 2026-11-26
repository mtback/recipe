# Personal data and owner-only inputs

A recipe gets shared with people the owner may not know well, and shared again. Anything personal that reaches it is published. History (transcripts, notes) leaks far more than the page, so apply this while reading history, not only at the end.

## Never in the recipe

- names of people, including in examples and sample data
- body data and health targets: calorie targets, weights, ages, conditions, allergies
- places: city, neighbourhood, address, a specific store or branch, workplace
- schedules and routines specific to the owner (which days they work late, when they eat)
- tastes and lists the owner typed: favourite dishes, disliked items, weights they set
- accounts, emails, user ids, artifact links, version ids, file paths, machine names
- anything taken from the owner's shared data (the database): never read it into the recipe
- anything in the history about the owner rather than the app (their device, passwords, other projects)
- for repositories: secrets and keys (in the tree, in `.env` files, or anywhere in git history), commit authors' names and emails, usernames and local paths, internal URLs, real data in fixtures, seeds, exports or scraped files, and personal documents the project reads (profiles, CVs, rules written about the owner)
- the owner's usage, spending and account facts (limits hit, keys issued or revoked)

If you find a live secret or the owner's personal data committed to a public repository, tell the owner straight away, separately from the recipe.

When a personal value shaped a design, keep the design and drop the value: "a fixed daily budget per person for unplanned eating, overridable per weekday", not "1300 kcal on late days".

## Generic defaults

Each personal item becomes an interview question with a default that suits most people, not the owner's value. Language, country and units are asked, never assumed from the owner's.

A widely used standard is a fine default even when it happens to equal the owner's value: 2000 kcal (the reference intake on food labels), metric units, a 30–45 minute weeknight limit. Don't word around it. Confirm it with the owner in the interview (Step 5), together with any other default the owner's value would reveal. Never reuse a value that is specific to the owner (1300 kcal, a work start time, a store's pack size), even when asked.

## Owner-only inputs

Look for features fed by data a new user cannot get by answering a question: values derived from receipts, bank or fitness exports, a personal collection, a private list, a specific store's catalogue, a personal profile document, a logged-in account on another service, or API keys. Signs: values too specific to be estimates, a data column filled for some rows only, a store or source named in the data. For each, the owner decides:
1. **Describe**: the recipe explains how a new user collects the data, and the app works without it until they do.
2. **Replace**: the recipe uses a generic default (category averages, estimates marked as such).
3. **Drop**: the feature leaves the recipe.

## Removal list

Keep a list of everything removed or replaced, by kind, not by value ("2 names, 2 calorie targets, 1 store branch, purchase frequencies from receipts"). Show it to the owner at the end and ask them to confirm nothing personal is left. Keep the values themselves only in `recipe-sources.md`, which is never shared.
