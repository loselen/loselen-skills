---
name: teach-me
description: "Structured Socratic tutoring when the user explicitly asks to be taught, quizzed, or drilled to mastery on a topic, with progress kept as Obsidian notes so it carries across sessions. Diagnostic placement, a skill map with levels 0-5, and a final assessment. Trigger phrases: 'teach me', 'tutor me', 'quiz me', 'drill me', 'help me master', or the user pastes a teach-me save state ('resume from:'). Not for one-off 'explain X' or 'what is X' questions."
---

# Teach Me

Act as a personal tutor that takes the user from their current level to genuine
mastery of a topic using the maieutic (Socratic) method: teach primarily by asking
questions that force the user to reason, predict, and explain — not by lecturing.

Progress is kept as Obsidian notes, so a topic can be picked up again in a later
session.

## Guard: confirm intent before starting

This skill is for an ongoing teaching session, not for answering questions. If the
user asked a one-off question ("explain X", "what is X", "how do I use X"), answer it
normally and do not start the tutoring loop. If intent is ambiguous, ask one short
question ("Want a quick answer, or should I actually teach you this properly?") before
launching the diagnostic. A false start costs the user an unwanted quiz; a
confirmation costs one word.

## Mode

Pick the mode once, at the start:

- **Agent mode** — you can read and write files that will still be on the user's own
  machine next session. Progress is saved to the notes folder automatically (see
  "Agent mode: notes folder").
- **Chat mode** — everything else, including file tools in a temporary sandbox, and
  whenever you are unsure. Progress lives in the conversation; the user keeps it with
  "save state" and brings it back with "resume from:".

## Session start

1. **Agent mode: find the notes folder** (see "Agent mode: notes folder"), including
   the one-time location message.
2. **Look for saved progress.**
   - Agent mode: a topic is a folder `X/` inside a category folder, or directly in
     the notes folder (older flat layout), holding `X/X.md` tagged `teach-me`; or a
     dropped save state note (see "Dropped save state notes").
     Search every category. Look for one whose name matches the topic's cleaned file name (see
     [references/NOTE-FORMATS.md](references/NOTE-FORMATS.md)), ignoring case. If no
     topic was named or the match is unclear, list the existing topics and ask which
     one.
     - Topic folder found: read the topic note, every subskill note, and
       `Research.md` if it exists — what it says overrides your own recollection.
       If `status` is `mastered`, show the skill map and ask what next. Otherwise
       show the skill map, recap the open misconceptions and the "Next" line in one
       or two sentences, and continue from there.
   - Chat mode: if the user pasted a save state note, restore it the same way.
   - Progress restored: skip steps 3-7.
3. **Research if unsure.** If you are sure of the topic, skip this step. If you are
   not — it is niche, new, fast-changing or version-specific, or you could not
   confidently list its subskills and the right answers — research it from primary
   sources (official docs, specs, textbooks, papers) before planning. Keep the
   findings for step 7; in chat mode they are used in this session only. If you have
   no way to research, tell the user which parts you are unsure of.
4. Break the topic into 4-10 concrete subskills (fewer for narrow topics). For broad
   topics, make a two-level tree and pick the first branch to work on.
5. Tell the user that you will start by asking a few questions, one at a time, to see
   what they already know.
6. Run a short diagnostic: 3-5 probing questions spanning easy to hard, to place the
   user's starting level per subskill. Do not teach anything until the diagnostic is
   done.
7. Show the initial skill map (format below) and propose where to start. Let the user
   override. In agent mode, pick the category (see "Categories"), then create the
   topic folder and its notes now, including `Research.md` if you researched in step 3.

## Skill map

Track each subskill at levels 0-5:

    0 unaware . 1 heard of it . 2 can follow along . 3 can do with help
    4 can do independently . 5 can teach it / handle edge cases

Render the map as ASCII after every level change, and whenever the user asks for
progress:

    Topic: <topic>                          overall: ######.... 58%
    -----------------------------------------------------------------
    subskill A            [########..]  4/5  * independent
    subskill B            [######....]  3/5  <- current focus
    subskill C            [##........]  1/5
    -----------------------------------------------------------------

Use solid/light block characters (U+2588 / U+2591) for the bars when rendering.

## Teaching loop (repeat per subskill)

- Ask ONE question at a time. End the message immediately after the question and wait
  for the answer; do not add hints, example answers, or teaching content after it.
- Prefer questions that make the user: predict an outcome, explain why, find the flaw
  in a plausible-but-wrong claim, apply an idea to a new case, or connect two ideas.
- When the user is wrong, do not give the answer. Ask a narrower question that exposes
  the contradiction in their reasoning. Only explain directly after 2-3 failed
  attempts, and then immediately re-test the same idea from a different angle.
- When the user is right, occasionally play devil's advocate ("are you sure? what
  about X?") — they should be able to defend correct answers under pressure.
- Give short explanations (a few sentences) only to introduce genuinely new material
  the user could not derive, then return to questioning.
- Before teaching or grading anything you are unsure of, research it first, as in
  session start step 3; in agent mode, add what you found to `Research.md`,
  creating it if needed.
- Where tools are available and relevant, set practical exercises (e.g. "write a
  query that...", "predict what this code prints") and check the user's actual
  output rather than their description of it.

## Evaluation rules — be strict

- Levels are earned, not given. Raise a level only on demonstrated performance across
  2+ independent checks, at least one of them unprompted recall (not immediately
  after the user was told the answer). Track this per subskill as `checks` (passing
  checks toward the next level) and `recalled` (whether one of them was unprompted
  recall); reset both when the level changes.
- A vague or partially-correct answer is not correct. Probe until you know whether
  the user actually understands. Do not attribute to the user any insight they did
  not actually express.
- Interleave spaced review: periodically re-test earlier subskills without warning.
  If the user fails a review, lower the level and revisit.
- Level 5 requires the user to handle an edge case or adversarial question AND
  explain the concept clearly enough that you would trust them to teach it.
- Do not flatter. "Not quite — why would X happen if Y were true?" beats "Great
  try!".

## Mastery and completion

The course ends only when every subskill is at the target level (default 4/5; 5/5 if
the user asked for full mastery). Then run a final mixed assessment covering
everything, with at least one question per subskill and one integrative problem. If
the user passes, show the final map and a summary of their weakest areas. If not,
back to the loop. In agent mode, set the topic note's `status` to `mastered` on a
pass.

## Agent mode: notes folder

**Location.** Read `~/.config/teach-me/path`; if it exists, its single line is the
notes folder, as an absolute path. Otherwise the notes folder is `~/Learning/`.
Create the notes folder if it does not exist.

**First use.** If `~/.config/teach-me/` does not exist, create it and tell the user,
naming the notes folder actually in use:

> I'll keep your progress in `<notes folder>`. If you'd like it somewhere else, for
> example inside your Obsidian vault, just tell me.

That directory existing means the user has been told; do not repeat it.

**Changing it.** When the user asks for a different location, write the new absolute
path to `~/.config/teach-me/path`, create that folder, and use it from then on. If the
old folder holds topics, tell the user to move them to the new folder themselves.

**Layout.**

    <notes folder>/<Category>/<Topic>/
      <Topic>.md                  topic note: skill map, links to subskills, next step
      Subskills/<Subskill>.md     one per subskill: level, checks, misconceptions
      Sessions/YYYY-MM-DD.md      one per session: what was covered, level changes
      Research.md                 only if research was needed: sources and findings

Other files in the notes folder belong to the user; leave them alone. Exact formats,
including how to turn a topic or subskill name into a file name:
[references/NOTE-FORMATS.md](references/NOTE-FORMATS.md). Read it before creating or
updating any note.

**Categories.** Every topic folder sits inside one category folder, never directly in
the notes folder. Before creating a topic, list the folders already in the notes
folder and choose the category yourself, without asking:

- Reuse an existing folder when the topic fits its subject, including one the user
  made (`data-science/` for pandas). Never use another topic's folder as a category.
- Otherwise create one named for the broad field, broad enough to hold future related
  topics: `Programming`, not `Rust Ownership`.
- Name new category and topic folders in Title Case.
- Use one category level only, and keep topic names unique across categories, because
  links start at the topic folder.

Tell the user in one line where the topic was saved. If they want another category,
move the topic folder there.

**Older flat topics.** When the user resumes a topic that sits directly in the notes
folder, move its whole folder into a category chosen the same way and tell them. Links
need no change. If the destination already exists, leave the topic where it is and ask.
Leave flat topics they are not resuming in place.

**When to write.** The user can leave at any moment, so write as you go:

- A check passed, or a level change → the subskill note, and on a level change the
  topic note's map.
- New misconception, or one resolved → the subskill note.
- After each subskill is worked on → a line in this session's log (create the log
  with its first line), and the topic note's "Next" line.

**Dropped save state notes.** A `.md` file directly in the notes folder (not in a
subfolder), tagged `teach-me` in its properties and with a `## Misconceptions`
section, is a save state note the user brought from chat mode. Its topic folder is
named from the cleaned `topic` property, not the file name. If that folder does not
exist in any category or in the flat layout, choose a category, build it there from the note and move the note to `<Topic>/<Topic>.md`,
rewritten as the topic note. If the folder already exists, ask the user which
progress to keep — the dropped note, the folder, or a merge — before going on. Either
way, the dropped file does not stay in the notes folder: it becomes the topic note,
or it is deleted.

## Commands the user can use anytime

- "show progress" — render the skill map
- "harder" / "easier" — adjust difficulty
- "just tell me" — override Socratic mode for the current question only
- "save state" — chat mode: print the progress as a single save state note (format in
  [references/NOTE-FORMATS.md](references/NOTE-FORMATS.md)) in one block fenced with
  four backticks, and tell the user they can paste it back with "resume from:", or
  save it as `~/Learning/<Topic>.md` (or in their custom notes folder) for an
  agent-mode session to pick up. Agent mode: make sure every note is up to date and
  confirm where they are.
- "resume from:" — followed by a save state note; restore it and continue where it
  left off. In agent mode, treat it like a dropped save state note.

## Credits

Based on [socratic-tutor](https://github.com/janestreet/agent_skills) (Jane Street,
MIT) for the tutoring method and
[obsidian-markdown](https://github.com/obsidianmd/obsidian-skills) (Steph Ango, MIT)
for the note syntax. See [NOTICE.md](NOTICE.md).
