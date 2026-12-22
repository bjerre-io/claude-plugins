---
name: plan
description: Turn a docver change document into beads (bd): an epic for the document and one bead per Plan item, linked by spec_id and metadata so docver shows them and drift. Use when the user says to plan, make beads for, or break down a change document, or after /docver:init offers a change with no beads. Run again after the document changes to add only what's new.
---

# /docver:plan <change document>

A change document says what to build; beads track the doing. This makes the beads from
the document without copying its text: each bead points at its section, and the document
explains. Design: docver set, `changes/project-onboarding.md` (Planning beads).

Needs a linked repo (`.docver.yaml` with `beads:`; else run /docver:init) and the docs
MCP. Beads are created with `docver-init bead` (on PATH while the plugin is on; also
`${CLAUDE_PLUGIN_ROOT}/bin/docver-init`), which fills `spec_id` and the metadata and
returns the bead that already exists instead of making a second one.

## Steps

1. **Which document.** The argument is a path (`changes/x.md`) or a docver reference
   (`docver:<set>/<path>`); the set defaults to the first in `.docver.yaml`. No argument:
   `list_changes` / `list_docs` for change documents with status proposed, ready or
   in-progress and no beads (`beads_for_doc`), and offer them.

2. **Read it at one commit.** `resolve_ref("docver:<set>/<path>")` for the path and the
   `commit`; `read_doc(set, path, ref=<commit>)`. Use that commit as `--sha` for every bead,
   so drift is measured from what you read.

3. **Items.** Under the `## Plan` heading (or `## Phases`, `## Steps`): each sub-heading is a
   group, and each `* [ ]` / `- [ ]` item under it is one bead. Ticked items (`[x]`) are
   done: no bead. An item with no checkbox list under its heading is itself one bead.
   - Section: the anchor slug of the heading the item sits under. Take it from
     `resolve_ref("docver:<set>/<path>#<guess>")`: `section_found` true means the slug is
     right. Never guess without checking.
   - Item text: the item's line as written, without the checkbox (it's how the bead is
     found again after edits).
   - Title: short and imperative, from the item (at most ~70 characters).
   - Acceptance: from a Tests or Acceptance section, only lines that clearly belong to
     the item.
   - Order: `--after` only where the document gives one (a later phase waits for an
     earlier one, "after X", numbered steps that depend on each other). Not otherwise.
   - Type `task`; `bug` for a fix, `chore` for housekeeping.

4. **Match.** `beads_for_doc(set, path)` lists what exists. Per item: covered (a bead with
   that section and item text), new, or changed (same section, item text edited: say so and
   propose reusing the bead, not a new one). Also list beads whose item is gone from the
   document: propose closing them, don't close on your own.

5. **Propose.** One table: epic (create or existing id), then per item: group, title,
   section, after, new or covered. Say how many beads would be made. **Wait for the
   user's yes** (they may drop or edit rows).

6. **Create.** Epic first:
   ```sh
   docver-init bead --set <set> --doc <path> --sha <commit> --type epic --title "<document title>"
   ```
   Then each item, in document order so `--after` ids exist:
   ```sh
   docver-init bead --set <set> --doc <path> --section <slug> --sha <commit> \
     --title "<title>" --item "<item text>" --parent <epic-id> [--after <id>,..] [--acceptance "..."]
   ```
   Each prints `{"id": ..., "created": true|false}`; `false` means it already existed.

7. **Report.** The epic and bead ids (created vs. existing), what's ready now (`bd ready`),
   and the document's link: https://design.bjerre.io/s/<set>/<path> (its Beads tab shows
   them within about 15 s). If the change's status is `proposed` or `ready`, offer to set it
   to `in-progress` (`set_change_status`).

## Rules

- Don't copy design text into beads: titles and item text only. The bead points; the
  document explains.
- Don't create beads without the user's yes on the table, and don't close or edit
  existing beads unasked.
- If the document has no Plan, say so and offer to draft one in the document first
  (write_docs), rather than inventing beads.
