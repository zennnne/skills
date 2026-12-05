---
name: auditing-claude-md
description: Audit a CLAUDE.md and classify every block keep / shrink / move-to-skill / move-to-rule / cut.
disable-model-invocation: true
---

# Auditing CLAUDE.md

Call the Skill tool with `writing-for-agents` before Phase 1 (it lives in the
`mattpocock-skills` plugin; if the bare name does not resolve, try
`mattpocock-skills:writing-for-agents`). Three of its levers do the work here:

- **Context load** — every kept line is paid on every turn, whether it fires or not.
- **Progressive disclosure** — reference belongs behind a pointer, not inline.
  This is what the **Shrink** bucket exists to apply.
- **Pruning** — duplication, caches of the environment, and no-ops come out.

Four phases: survey, classify all content, get per-item approval, then apply.

## Phase 0 — Survey before classifying

Two of the cut criteria below are undecidable from CLAUDE.md alone, and a cut
made without the surrounding facts silently breaks other files. Gather first.

1. **Pick the file and its scope.** Audit the path given as an argument;
   with no argument, audit `CLAUDE.md` in the working directory. A file under
   `~/.claude/` is **global scope** — skills dir `~/.claude/skills/`, rules dir
   `~/.claude/rules/`. A file at a project root is **project scope** —
   `.claude/skills/` and `.claude/rules/`. Record which.
2. **Back up.** Copy the file to `CLAUDE.md.bak` beside it. The target is often
   hand-curated and often not in git.
3. **Measure the baseline.** Record `wc -l` and `wc -m` (characters). Report
   characters, not bytes — `wc -c` inflates the reduction on any non-Latin file,
   because cut material skews more ASCII than kept material. Add the counts of
   every `@path` import — imported files load alongside the file. Exclude
   block-level `<!-- -->` comments outside code blocks — they are stripped
   before loading.
4. **Read the environment the audit judges against:** `settings.json` /
   `settings.local.json` for hooks, every `SKILL.md` frontmatter in the scope's
   skills dir, every rule file and its `paths:` in the scope's rules dir, the
   directory layout, and any memory index loaded each session.
5. **Grep the repo for inbound references to each section** — by name and by
   ordinal. A rule cited elsewhere as "rule 3" is load-bearing: cutting any
   earlier item in that list renumbers it and breaks the citation silently.
6. **Resolve every outbound reference** the text expects to exist now — each
   file path, skill, and command it tells the agent to read or run. Resolve a
   path against the base the text means (a page's folder, `wiki/`, a parent
   directory), not only the file's own directory; resolve a skill against
   project, global, and plugin skills. Placeholders, globs, examples, files
   the instructions create later, and stated absences are not references.
   Record each one that fails to resolve as **dead**.

**Done when** scope, backup, baseline numbers, the hook list, the existing skill
and rule lists, the inbound-reference map, and the dead-reference list are all
in hand.

## Phase 1 — Classify every block

Classify each logical block (line or group of related lines) into one of five
buckets. Structural lines — blank lines, `---` rules, a heading whose section
survives — count with the block they enclose; a heading whose content all leaves
goes with it.

Done when **every block of CLAUDE.md is in exactly one bucket**.

On top of its bucket, a block earns a **rot flag** if it names a specific file
path, function name, count, or version number — these go stale the moment the
code changes, so a rot-flagged block leans toward cut, or toward **Shrink** as a
principle that references no specifics.

A block holding a **dead** reference earns a **dead flag** whatever its bucket.
The target may have moved, been retired, or be planned and not yet created, so
the user decides in Phase 2.

A block earns a **conflict flag** if a hook, skill, or rule from Phase 0 says
the opposite. In Phase 2 the user picks which side wins; when CLAUDE.md wins,
the other file is fixed in Phase 3 alongside the inbound references.

### Cut — remove entirely

Remove if ANY of the following is true:

- **Discoverable from code** — a cache of what the environment already states:
  package.json scripts, architecture readable from folder structure or imports,
  tech stack in config files, patterns already present in the code. In a project
  with no code, the equivalent sources are the spec file that owns the detail,
  the directory listing, and the dated decision record.
- **Redundant with hooks** — duplication of what a hook already enforces
  deterministically. Decide this against the hook list from Phase 0.
- **Already owned by a skill or rule** — an existing `SKILL.md` or rule file
  states this. Moving it would create a third copy; cut it and let that file
  own it.
- **Meta-commentary** — lines explaining what the file itself is for.
- **Use-case-specific in global scope** — one task type's material (frontend,
  DB, testing) paying context load on every request.

A block with an inbound reference is not cut until the referring file is fixed
in the same pass, or the block is shrunk instead.

### Shrink — keep the meaning, disclose the detail

Shrink when the block is wanted but its detail belongs one rung down: the
authoritative version lives in another file, or could, and CLAUDE.md needs only
enough to fire the pointer. This is the disposition for a rot-flagged block
worth keeping — rewrite it as a principle naming no specifics.

State the replacement text. Front-load the leading word, name the condition that
should send the agent to the target, and drop identity the target already carries.
Write the target as a plain path in backticks: an `@path` import loads the
target alongside the file, so the shrink saves nothing.

### Move to skill

Move when the block is tied to a **task type**:

- Steering toward a best practice, preferred library, or coding pattern.
- A how-to procedure only needed during a specific workflow.
- A "always use X, not Y" reminder that applies only to certain task types.

Propose a skill name and a one-line trigger description.

### Move to rule

Move when the block is tied to **file paths** — it applies whenever the agent
touches matching files, whatever the task ("files in `src/api/` must ..."). A
path-scoped rule loads only when the agent reads or edits a matching file, so
move a block only when all the work it governs happens inside matching files. A
block whose work ends in chat, or is needed before any matching file is touched,
belongs in another bucket.

Propose a rule filename and its `paths:` globs. A rule without `paths:` loads
every session, so a block with no nameable globs stays in another bucket.

### Keep

Keep what the agent **cannot discover** through exploration:

- Environment quirks invisible in code (WSL, unusual paths, OS constraints).
- Hard constraints imposed externally (compliance, infra rules).
- Universal behavioral overrides tuned through experience that apply to every
  task type without exception.

Keep two further classes even though a fuller copy exists elsewhere:

- **Context pointers** — a line whose job is to name out-of-context material and
  encode when to reach it. Its value is in its wording, not its content.
- **Deliberate duplication where failure is expensive** — a rule the user
  identifies as non-negotiable earns its always-loaded cost.

---

## Phase 2 — Per-item approval

Present every non-keep item and every conflict- or dead-flagged item as one
numbered list in a single message, then wait for the user's picks in a single
reply. Use the `AskUserQuestion` tool only if it is both present **and**
permitted — on many setups it exists but sits in `permissions.deny`, so text is
the working path, not the fallback.

For each item show:
- The original text
- Proposed action (cut / shrink to `<new text>` / move to skill `<name>` /
  move to rule `<file>` with `<globs>`)
- **Pro:** why doing this improves things (token savings, rot prevention, etc.)
- **Con:** what is lost or risked if this is removed, including any inbound
  reference found in Phase 0
- For a conflict-flagged block: the opposing text and its file, and which side
  should win
- For a dead-flagged block: the reference, where it was looked for, and a
  choice of repoint to `<new target>` / keep as planned / cut the reference

Options to offer — the proposed action, plus every other bucket that applies:
- **Apply as proposed**
- **Keep it** — leave this block in CLAUDE.md as-is
- **Shrink instead** — keep the meaning, disclose the detail
- **Move to skill instead** — extract to a skill
- **Move to rule instead** — extract to a path-scoped rule
- **Cut instead** — just delete it

Collect all answers before making any file changes.

---

## Phase 3 — Apply approved changes

After all items are answered, apply in one pass:

1. Edit CLAUDE.md — remove approved cuts, replace approved shrinks with their
   new text, remove moved blocks, and apply each dead-flag choice.
2. Fix every inbound reference the change breaks: repoint files that named a
   moved block, and renumber citations to any numbered list that lost an item.
   Rewrite the losing side of every conflict where CLAUDE.md won.
3. For each approved "move to skill" — create `<skills-dir>/<name>/SKILL.md`,
   where `<skills-dir>` is the one recorded in Phase 0. The directory name and
   the frontmatter `name:` must match. Write it **model-invoked** — omit
   `disable-model-invocation` and give it a description carrying its trigger
   branches — so the agent reaches it on its own when that task type comes up.
   Prune it against `writing-for-agents` and give each step a completion
   criterion.
4. For each approved "move to rule" — create `<rules-dir>/<file>.md`, where
   `<rules-dir>` is the one recorded in Phase 0, opening with frontmatter
   `paths:` set to the approved globs, followed by the block's text.
5. Report a summary:
   - Blocks cut: N (M lines)
   - Blocks shrunk: N (M lines to K lines)
   - Blocks moved to skill: N (list skill names and paths)
   - Blocks moved to rule: N (list rule files and their globs)
   - Blocks kept: N
   - Inbound references repaired: N (list the files)
   - Dead references and conflicts resolved: N (each with the choice made)
   - Size reduction: the Phase 0 baseline and the new `wc -l` / `wc -m`, with
     the percentage and the unit named.
