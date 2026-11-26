# recipe

Turn a project you built into a **recipe**: a paste-ready prompt that a friend can give Claude to build something like it, tailored to them. The project can be a published claude.ai artifact or a code repository. The recipe makes Claude interview the new person, write a spec with acceptance tests, wait for their yes, and build: in one go for an artifact, milestone by milestone for a code project. It carries your project's design and the lessons from building it, but none of your personal data.

## Install

**Claude Code**

```
/plugin marketplace add mtback/recipe
/plugin install recipe@recipe
```

Or from your shell:

```bash
claude plugin marketplace add mtback/recipe
claude plugin install recipe@recipe
```

To get updates later: `/plugin marketplace update recipe`.

**Claude app (claude.ai / desktop)**

Download `recipe.plugin` from the [latest release](https://github.com/mtback/recipe/releases/latest) and upload it as a plugin in the app.

## Skills

- **recipe-make** (`/recipe:recipe-make`): give it an artifact link, a GitHub link, or a local folder. It inventories the project, reads whatever build history it can find (including Claude Code transcripts and git history), asks you about anything it can't settle, removes personal data, and writes `recipe.md` plus a private `recipe-sources.md` for later updates. Test runs are logged in `recipe-runlog.md`.
- **recipe-notes** (`/recipe:recipe-notes`): use while building a project you might share. It keeps "why" comments in the code and a notes file with the project, so a later recipe doesn't depend on finding the build conversations.

## Where it works

| Project type | Claude app | Claude Code |
| --- | --- | --- |
| Code repository (GitHub link or local folder) | Yes | Yes |
| Published claude.ai artifact | Yes | Only in sessions that have the Artifact tool |

Reading an artifact needs the Artifact tool, which is part of the Claude app. Plain Claude Code in a terminal can make recipes from repositories only.

## Limits

It works only on projects your account can open and that are yours. It reads code but never runs it. Without build history it asks you more questions. An optional test build (expensive) checks that the recipe reproduces the project.

## Sharing a recipe

`recipe.md` is safe to share: personal values are replaced with interview questions. `recipe-sources.md` is private (it records where the recipe came from) and should not be shared.

## License

[MIT](LICENSE)
