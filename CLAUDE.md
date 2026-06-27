# CLAUDE.md

Guidance for AI assistants (Claude Code and others) working in this repository.

## What this repository is

This is a **GitHub special profile repository**. Because its name (`Archikatz`)
matches the owner's username (`Archikatz`), GitHub renders the root `README.md`
on the owner's public profile page at https://github.com/Archikatz.

There is no application here: no source code, build system, dependencies, tests,
or CI. The entire deliverable is the rendered `README.md`. Treat this repo as a
**content/documentation project**, not a software project.

## Repository structure

```
.
├── README.md    # The profile content shown on github.com/Archikatz
└── CLAUDE.md    # This file
```

That's the complete tree. If you find yourself looking for `package.json`, a
`src/` directory, or a test suite, stop — none exist, and none should be added
unless the user explicitly asks to turn this into a real project.

## The profile README

`README.md` is GitHub-Flavored Markdown rendered in the profile context. Key
points when editing it:

- The HTML comment block at the bottom (`<!--- ... --->`) is a GitHub-provided
  hint to the user. It does not render. Leave it in place unless asked to remove
  it; it's harmless and explains the repo's purpose to a human visitor.
- Keep edits to the README focused on profile content: intro/bio, interests,
  current learning, collaboration interests, contact info, badges, and stats.
- Markdown only — no build step transforms this file. What you write is what
  renders.
- Watch for typos in existing copy (the current README contains a couple, e.g.
  "aout APIS"). Fix them only when the change is part of the user's request or
  they ask for a cleanup; don't make unsolicited edits.

## Development workflow

There is nothing to install, build, or run. The workflow is purely editorial:

1. Edit `README.md` (or other Markdown).
2. Preview the rendering mentally or via any Markdown previewer — GitHub renders
   it on push; there is no local server.
3. Commit and push.

### Git conventions

- **Active development branch:** `claude/claude-md-docs-g23ve2`. Commit and push
  work there unless the user directs otherwise. Do not push to `main` without
  explicit permission.
- Push with `git push -u origin claude/claude-md-docs-g23ve2`.
- Use clear, descriptive commit messages.
- Do **not** open a pull request unless the user explicitly asks for one.

## Conventions for AI assistants

- **Don't manufacture structure.** This is a one-file content repo. Resist the
  urge to scaffold tooling, add linters, or invent architecture that isn't here.
- **Match the existing tone.** The README is a personal, friendly profile with
  emoji bullet points. Preserve that voice when editing.
- **Stay in scope.** Profile READMEs are public-facing. Don't add personal,
  sensitive, or speculative information the user hasn't supplied.
- **Verify before claiming done.** After edits, re-read the file to confirm the
  Markdown renders as intended (links, badges, image URLs all valid).
