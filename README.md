# claude-plugins

A Claude Code plugin marketplace for the bjerre.io projects.

```
/plugin marketplace add https://git.bjerre.io/bjerre-io/claude-plugins.git
/plugin install docver@bjerre-io
```

| Plugin | What it does |
| --- | --- |
| `docver` | `/docver:init` in any repo: link it to its [docver](https://design.bjerre.io) doc set, set up beads (`bd`) on the Dolt server, write the AGENTS.md block that tells agents how to work. `/docver:plan <change doc>`: an epic and one bead per Plan item, linked to their sections; run again to add only what's new. Design: docver set, `changes/project-onboarding.md` |

The docver plugin needs the docs MCP server (`https://api.bjerre.io/mcp/docs`) configured in Claude Code, and for beads, Nebula and `bd` (the fleet's version: `nix profile add .#beads` in app_deploy).

### Agent sessions

Once per laptop: make a personal token in the web app (design.bjerre.io/tokens, shown once) and save it with

```
"$(ls -d ~/.claude/plugins/cache/bjerre-io/docver/*/ | tail -1)"bin/docver-sessions login
```

From then on every session is uploaded when it ends (in the background); `docver-sessions backfill --dry-run` lists what the sessions you already have would send, and `backfill` sends them. Nothing is sent from a repo without `.docver.yaml`, and a repo with `secrets/` or `.sops.yaml` sends no text whatever its setting. Uploads are logged in `~/.local/state/docver/sessions.log`.
