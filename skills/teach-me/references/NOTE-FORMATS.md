# Note formats

Every note is Obsidian Flavored Markdown. Use the templates below as written; fill in
the `<...>` parts. Dates are `YYYY-MM-DD`.

## File names

Topic and subskill names become folder and file names. Remove the characters
`\ / : # ^ | [ ]` and collapse the spaces left behind: `TCP/IP` → `TCPIP`,
`Rust: Ownership` → `Rust Ownership`. Use the cleaned name everywhere a path or link
needs it (`<Topic>` and `<Subskill>` below), and the original name in the note's
`#` heading and as a link's shown text.

Topic folders live inside a category folder: `<Topic>/...` in the headings and
templates below means `<notes folder>/<Category>/<Topic>/...` on disk. Clean category
names the same way.

## Obsidian syntax used here

- **Properties**: YAML frontmatter between `---` lines at the very top of the file.
  Every note carries `tags: [teach-me]`. Always quote the `topic` value. A property
  that links to a note is a quoted wikilink:
  `topic: "[[Rust Ownership/Rust Ownership|Rust Ownership]]"`.
- **Wikilinks**: `[[path|shown text]]`, the path without `.md`. Always start the
  path at the topic folder, without the category, so links survive a move between
  categories: `[[Rust Ownership/Subskills/Basics|Basics]]`, never a bare
  `[[Basics]]`, which can match another topic's note. Inside a table, escape the
  pipe:
  `[[Rust Ownership/Subskills/Basics\|Basics]]`.
- **Callouts**: a blockquote whose first line is `> [!type] Title`; every following
  line of the callout starts with `>`. Types used here: `failure` (open
  misconception), `success` (resolved misconception).
- Leave a blank line before every table and every callout, or Obsidian renders it as
  plain text.

## Topic note — `<Topic>/<Topic>.md`

```markdown
---
topic: "<Topic name>"
target_level: 4
status: learning
tags: [teach-me]
---
# <Topic name>

Research: [[<Topic>/Research|Research]]

## Skill map

| Subskill | Level |
|---|---|
| [[<Topic>/Subskills/<Subskill A>\|<Subskill A name>]] | 4 |
| [[<Topic>/Subskills/<Subskill B>\|<Subskill B name>]] | 3 |
| [[<Topic>/Subskills/<Subskill C>\|<Subskill C name>]] | 1 |

## Next

[[<Topic>/Subskills/<Subskill B>|<Subskill B name>]] — <what to work on next, specific enough to start from cold>
```

`status` is `learning` or `mastered`. Keep the map rows in teaching order.
Write the `Research:` line only when `<Topic>/Research.md` exists; add it when that
file is created.

## Subskill note — `<Topic>/Subskills/<Subskill>.md`

```markdown
---
topic: "[[<Topic>/<Topic>|<Topic name>]]"
level: 3
checks: 1
recalled: false
tags: [teach-me]
---
# <Subskill name>

## Misconceptions

> [!failure] <short name>
> <what the user believes, in their own terms, and why it is wrong>

> [!success] <short name>
> <a misconception the user has since corrected>
```

`checks` and `recalled` are defined in the skill's evaluation rules. Write a callout
only for a real misconception, and leave out the `## Misconceptions` section when
there are none. When a misconception is fixed, change its callout from `failure` to
`success`; keep it.

## Session log — `<Topic>/Sessions/<date>.md`

One file per session. If today's file already exists, name the new one
`<date>-2.md`, then `<date>-3.md`, and so on.

```markdown
---
date: <date>
topic: "[[<Topic>/<Topic>|<Topic name>]]"
tags: [teach-me]
---
# <Topic name> — <date>

## Covered

- [[<Topic>/Subskills/<Subskill B>|<Subskill B name>]] 2 → 3: <what was done and how the user did>
- [[<Topic>/Subskills/<Subskill A>|<Subskill A name>]] review passed, stays 4
```

## Save state note

Chat mode's "save state" prints this single note; "resume from:" reads it; the user
can drop it into the notes folder as `<Topic>.md`. It holds everything needed to
continue.

```markdown
---
topic: "<Topic name>"
target_level: 4
status: learning
tags: [teach-me]
---
# <Topic name>

## Skill map

| Subskill | Level | Checks | Recalled |
|---|---|---|---|
| [[<Topic>/Subskills/<Subskill A>\|<Subskill A name>]] | 4 | 0 | no |
| [[<Topic>/Subskills/<Subskill B>\|<Subskill B name>]] | 2 | 1 | yes |
| [[<Topic>/Subskills/<Subskill C>\|<Subskill C name>]] | 1 | 0 | no |

## Misconceptions

> [!failure] <Subskill B name> — <short name>
> <what the user believes, and why it is wrong>

## Next

[[<Topic>/Subskills/<Subskill B>|<Subskill B name>]] — <what to work on next>
```

Always include the `## Misconceptions` heading, with `None.` under it when there are
none: it is what marks this as a save state note.

To build a topic folder from it: one subskill note per map row (`level`, `checks`,
`recalled` from the row; its misconceptions from the callouts naming it), then rewrite
the note itself in the topic note format at `<Topic>/<Topic>.md`.

## Research note — `<Topic>/Research.md`

Written only when research was needed. Add to it in later sessions; keep earlier
findings unless a newer source corrects them.

```markdown
---
topic: "[[<Topic>/<Topic>|<Topic name>]]"
tags: [teach-me]
---
# <Topic name> — Research

## Findings

- <fact or correction the teaching depends on> — [<source title>](<url>)

## Sources

- [<source title>](<url>) — <what it covers; version or date if it matters>
```
