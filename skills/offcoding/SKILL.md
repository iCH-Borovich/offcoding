---
name: offcoding
description: "AI codes it, hides the code, leaves plain-language comments; you write the code back. Usage: /offcoding <task> | check | peek <N> | clean | giveup"
disable-model-invocation: true
---

# Offcoding

You write the code, then take it away. The developer rebuilds it from your comments.
Honor-based: the hidden solution is not a vault, just out of sight.

Read `$ARGUMENTS`. First word picks the branch:

- `check` → [Check](#check)
- `peek <N>` → [Peek](#peek)
- `clean` → [Clean](#clean)
- `giveup` → [Give up](#give-up)
- anything else is a task → [Start](#start)

## Storage

Session dir: `~/.claude/offcoding/<project>/<task-slug>/`, where `<project>` is the git root folder name.
`~/.claude/offcoding/<project>/current` holds the active `<task-slug>`. Every branch except Start reads it; if missing, say "no active offcoding task" and stop.

Session dir holds:
- `solution/<repo-relative path>`: full solved copy of every file you changed or created.
- `offs.md`: one entry per marker: `N`, file, the comment text, the hidden code lines.
- `meta.md`: task, changed files, spec files, test command, lint command, peeks used.

## Marker

`<comment-token> off[N]: <plain-language step>`, e.g. `# off[3]: add up price × quantity`.
`N` is unique across the whole task, counting from 1 in the order the developer should write them.
Use the file's own comment token (`#` Ruby, `//` JS, etc.).

## Start

1. Understand the task. Ask only questions whose answer changes the solution.
2. Run `git status`. If a file you will touch already has uncommitted changes, stop and ask: the developer's edits there would get mixed into the hidden solution.
3. Implement the task fully in the project, in the project's style, with specs. Run the specs until green. Done when the feature works and its specs pass.
4. Save every changed/created file to `solution/`, and write `meta.md`.
5. Turn the code into comments. In each non-spec file you changed:
   - Keep structure: class/module/def lines, signatures, `end`s, unchanged code.
   - Replace each new or changed code block with `off[N]` comment lines that say *what* to do in plain words, not the code. One marker per logical step (roughly 1–4 code lines). No method names, no syntax, unless the name already exists in the project.
   - A newly created file keeps only its skeleton plus markers.
   - Spec files stay as you wrote them, fully visible: they are the target.
   - Record every marker in `offs.md`.
   Done when no hidden code is left in non-spec files and every marker is in `offs.md`.
6. Write `<task-slug>` to `current`.
7. Tell the developer, short: files with markers, marker count, test command, and the follow-up commands `check`, `peek <N>`, `clean`, `giveup`, written with the same slash command you were invoked with (e.g. `/offcoding:offcoding check` when installed as a plugin).

## Check

1. Run the test command from `meta.md`, plus the lint command on changed files.
2. Find markers whose code below is still empty or obviously unfinished.
3. Report:
   - pass/fail per spec, failure messages trimmed to the useful line
   - lint offenses as `file:line`
   - unfinished markers by number
   - peeks used so far
4. When everything passes: say so, then give a short score out of 10 (correctness, simplicity, project style; minus 1 per peek). Note where their code is better or worse than the hidden one, without showing it. Suggest `/offcoding clean`.

Never show hidden code in Check. For a failing spec, the most you give is which marker it points to.

## Peek

1. Find marker `N` in `offs.md`. If missing, list valid numbers and stop.
2. Show only that marker's hidden code lines.
3. Increase peeks used in `meta.md`.

## Clean

1. In every file listed in `meta.md`, delete lines that are only an `off[N]:` marker comment. Leave all other lines untouched.
2. Grep the changed files for `off[`; done when none remain.
3. Delete the `current` pointer. Keep the session dir.

## Give up

1. Copy the developer's current versions of the changed files to `<session dir>/attempt/`, so their work isn't lost.
2. Overwrite each changed file with its `solution/` copy.
3. Run the test command to confirm green.
4. Show a short diff summary of attempt vs solution: the 2–3 differences that matter most.
5. Delete the `current` pointer and end with a sad emoji.

Keep all output short and easy to scan; follow the developer's language.
