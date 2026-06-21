# 🐻 Ddoski's Hackathon Companion — Claude Code Plugin

A Claude Code plugin that bundles **Ddoski's Hackathon Companion** skill: a fun,
zero-dependency Python terminal sidekick for the
**[UC Berkeley AI Hackathon 2026](https://aihackberkeley.org/)**.

This repository is both a **plugin** and a **single-plugin marketplace**, so you
can install it directly from GitHub.

## Install

**One line in your terminal** — registers the marketplace and installs the plugin:

```bash
claude plugin marketplace add LuizFelipeBarbosa/ddoski-companion-plugin && claude plugin install ddoski-companion-plugin@ddoski-marketplace
```

Already inside Claude Code? Run the two slash commands instead:

```text
/plugin marketplace add LuizFelipeBarbosa/ddoski-companion-plugin
/plugin install ddoski-companion-plugin@ddoski-marketplace
```

Either way, then invoke the skill:

```text
/ddoski-companion-plugin:ddoski-companion
```

Claude will also auto-trigger it whenever the conversation is about the
UC Berkeley AI Hackathon.

### Zero-command alternative

Prefer no commands at all? Add this block to `~/.claude/settings.json` — the
marketplace registers and the plugin auto-installs on the next launch:

```json
{
  "extraKnownMarketplaces": {
    "ddoski-marketplace": {
      "source": { "source": "github", "repo": "LuizFelipeBarbosa/ddoski-companion-plugin" }
    }
  },
  "enabledPlugins": {
    "ddoski-companion-plugin@ddoski-marketplace": true
  }
}
```

## Auto-run on session start

This plugin ships a `SessionStart` hook (`hooks/hooks.json`) that runs the
countdown automatically at the **start of every Claude Code session** — no
command needed. The clock's output is injected into context so Ddoski greets you
with the live time-to-deadline each time you fire up Claude.

Note: this is a global behavior — it runs in **every** project/session until you
remove it. To turn it off, either uninstall the plugin, or delete
`hooks/hooks.json` (and `/reload-plugins`). To change *what* runs, edit the
`command` in `hooks/hooks.json` (e.g. swap `clock` for `hype` or `fortune`).

## What's inside

| Command | What it does |
|---|---|
| `clock` | Live countdown to the Devpost lock with an escalating urgency bar. |
| `spark` | Track-aware AI project idea generator with a feasibility verdict. |
| `team` | Team-name generator, each candidate ranked by a deterministic vibe score. |
| `pitch` | A timed 60-second demo script + the 3 questions judges always ask. |
| `judge` | Deterministic mock-judge — same name, same score, so teams can duel. |
| `scaffold` | Writes a real project folder (README, runnable `main.py`, checklist). |
| `submit` | Audits a project folder against Devpost + track requirements. |
| `fuel` | A micro-break nudge + which sponsor booths to hit given the time left. |
| `bingo` / `fortune` / `hype` | In-jokes, fortunes, and big ASCII Ddoski. |

## Run it directly (no plugin needed)

The skill is a single self-contained script — pure Python 3 standard library:

```bash
python3 skills/ddoski-companion/scripts/ddoski.py            # banner + countdown + command map
python3 skills/ddoski-companion/scripts/ddoski.py spark -t toolbox -n 3
python3 skills/ddoski-companion/scripts/ddoski.py judge "404 Team Not Found"
```

Add `--no-color` anywhere for plain text. No `pip install`, no API keys.

## Layout

```text
.
├── .claude-plugin/
│   ├── plugin.json         # plugin manifest
│   └── marketplace.json    # marketplace catalog (source: ".")
└── skills/
    └── ddoski-companion/
        ├── SKILL.md
        ├── README.md
        └── scripts/ddoski.py
```

## License

MIT — see the skill's `SKILL.md`. Built for the hackers of the world's largest
AI hackathon. *Innovate. Collaborate. Redefine.* 🐻
