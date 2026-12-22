---
name: init
description: Link the current repo to its docver doc set and its beads (bd) database, and write the AGENTS.md block that tells agents how to work it. Use when landing in a repo that has no .docver.yaml, when the user says to set up docver or beads for a project, or when `docver-init status` shows something missing, broken or stale.
---

# /docver:init

Land in a repo and leave it linked: the repo names its doc set (`.docver.yaml`), the doc
set names the repo and its beads database back (its `docver.yaml`), beads live on the Dolt
server, and AGENTS.md tells any agent how to work. Design: docver set,
`changes/project-onboarding.md`.

The plumbing is `${CLAUDE_PLUGIN_ROOT}/bin/docver-init` (on PATH as `docver-init` while the
plugin is on). Every step checks first and does only what's missing: running /docver:init
again on a linked repo is how you repair or refresh it.

## Steps

1. **Look.** Run `docver-init status --json`. Read the repo's README, AGENTS.md or
   CLAUDE.md, and its top-level layout, enough to say in a sentence what it is.

2. **Find the doc set.** `find_doc_sets` (docs MCP) with the repo's name and with words
   from what it is. Several repos may share one set (docver and docver-web share `docver`).
   - One clear match: propose it.
   - No match: propose creating one. **Never create a doc set without the user's yes**
     (create_doc_set, kind `project`; a new set gets the four spaces: spec, research,
     changes, qa).
   - Ask the user to confirm the set before writing anything.

3. **Beads database and prefix.** The database is named after the repo with `-` as `_`
   (`docver-web` → `docver_web`); the prefix is 2–4 lowercase letters from the name.
   Prefixes must be unique across all sets: check every set's `beads` (get_doc_set on each
   from find_doc_sets) and refuse a prefix that's taken; propose another. Skip beads only
   if the user says so.
   Then `docver-init beads <database> <prefix>`: it creates the database on the Dolt
   server (`ssh db-1 sudo dolt-provision`, no deploy), runs `bd init` in server mode and
   removes a git sync remote. It needs Nebula, `bd`, the beads credentials file and
   `git config --global docver.doltUser`; it says which is missing.

4. **The repo's side.** `docver-init link <set>[,<other sets>] --database <db> --prefix <p>`
   writes `.docver.yaml`. A repo with `secrets/` or `.sops.yaml` gets `transcripts: index`
   (status says so); ask before setting `on` there.

5. **The set's side.** read_doc the set's `docver.yaml` on main, add the repo and the
   beads link, keep everything else as it is, and write_docs it back (base_commit = main's
   head):
   ```yaml
   repo: ssh://git@10.42.0.1:2222/<owner>/<repo>.git    # a list when several repos share the set
   beads:
     - database: <db>
       prefix: <prefix>
   ```
   The repo URL is `git remote get-url origin`. docver picks the link up when it reindexes
   (a minute or so); get_doc_set then shows `repos` and `beads`.

6. **Agent instructions.** `docver-init agents` writes the block between
   `<!-- docver:begin -->` and `<!-- docver:end -->` in AGENTS.md (and CLAUDE.md with
   `@AGENTS.md` if there's none). Text outside the markers is the user's: don't touch it.
   Don't run `bd setup claude` or `bd onboard`: the block replaces them.

7. **Check.** `docver-init status` again: every row ok. `bd ready` answers.

8. **Report.** One short list: the set (with its link, https://design.bjerre.io/s/<set>),
   database and prefix, what was created or changed, and the files to commit
   (`.docver.yaml`, `.beads/` config, AGENTS.md, CLAUDE.md). Don't commit unless asked.
   Next: offer the change documents with no beads (status proposed, ready or
   in-progress; `beads_for_doc`) and run `/docver:plan` on the one the user picks.

## Rules

- Ask before creating a doc set, a database, or changing another set's files.
- Never put a password on a command line or in the conversation; `docver-init` reads it
  from the beads credentials file.
- If a step fails, stop there, say what failed and what would fix it; the steps before
  it stay done and running /docver:init again continues.
