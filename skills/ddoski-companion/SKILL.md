---
name: ddoski-companion
description: >
  Ddoski's Hackathon Companion -- a zero-dependency Python CLI sidekick for the
  UC Berkeley AI Hackathon 2026 (aihackberkeley.org). Use when someone is at /
  prepping for / joking about the hackathon and wants to: count down to the
  submission deadline, generate track-aware AI project ideas, brainstorm team
  names, write a 60-second pitch, get a mock-judge score, scaffold a real project
  folder, audit a submission, or just get hyped (bingo, fortunes, ASCII Ddoski).
license: MIT
allowed-tools: Bash
metadata:
  event: UC Berkeley AI Hackathon 2026
  homepage: https://aihackberkeley.org/
---

# Ddoski's Hackathon Companion

A single self-contained Python 3 script (`scripts/ddoski.py`) that is a fun,
genuinely useful terminal sidekick for the **UC Berkeley AI Hackathon 2026**.
Zero dependencies (standard library only), pure ANSI color, runnable instantly.

Ddoski is the event's bear mascot. Every command is narrated in Ddoski's voice
and is **time-aware** -- it reads the event clock and changes its tone from
"fresh & fearless" early on to "T-minus panic" near the deadline.

## Setup check

```bash
python3 --version        # needs Python 3.8+
python3 scripts/ddoski.py    # prints the banner + command map
```

No install, no pip, no API keys. Add `--no-color` to any command for plain text.

## The "fate" engine

Anything that scores or generates from a *name* (`team --vibe`, `judge`,
`pitch`, `scaffold`) is seeded by a SHA-256 hash of that name. **Same name =>
same result, always.** It reads like destiny, not RNG, and lets teams duel
fairly on mock-judge scores. Pass `--seed <x>` to make idea/bingo/fortune
batches reproducible too.

## Commands

Run `python3 scripts/ddoski.py <command> -h` for full flags.

| Command | What it does |
|---|---|
| `clock` | Live countdown to the Devpost lock with a color-shifting urgency bar, checkpoints, and escalating Ddoski narration. `--live` refreshes every second. |
| `spark` | Track-aware idea generator: remixes a problem x build x twist x sponsor stack with a feasibility verdict. `-t <track>`, `-n <count>`, `--sponsor <name>`. |
| `team` | Fires team-name candidates, each with a deterministic vibe score (0-100). `--vibe "<name>"` scores one name you already love. |
| `pitch` | Builds a timed 60-second demo script + the 3 questions judges always ask. `--chaos` swaps in an absurd sponsor-stuffed mad-lib. |
| `judge` | Deterministic mock-judge: 5 weighted criteria, a total, a tier, and a roast. Same name = same score, so teams can compete. |
| `scaffold` | Writes a **real** project folder (README, runnable `main.py`, `.env.example`, Devpost checklist, `.gitignore`) wired for chosen sponsors. |
| `submit` | Audits a project folder against Devpost + track requirements and prints a pass/fail board. |
| `fuel` | A morale + logistics break: a micro-break nudge plus which sponsor booths are worth hitting given how much time is left. |
| `bingo` | A 5x5 hacker-bingo card of real event in-jokes with Ddoski as the free space. `--seed <team>` shares one card. |
| `fortune` | A hacker fortune cookie + a lucky sponsor and lucky track for the day. |
| `hype` | Big ASCII Ddoski + a personalized hype blast. `hype <name>` to pump up a teammate. |

## Common flags

- `--no-color` -- disable ANSI color (also auto-disabled when piped, or via `NO_COLOR`).
- `--now "YYYY-MM-DD HH:MM"` -- (clock/fuel/submit) pretend it's a different time; great for demos after the event.
- `--deadline "YYYY-MM-DD HH:MM"` -- (clock/fuel/submit) point the countdown at your own deadline.
- `--seed <x>` -- (spark/team/bingo/fortune) reproducible output.

## Example flow (the guided 24h journey)

```bash
python3 scripts/ddoski.py clock                       # how long do I have?
python3 scripts/ddoski.py spark -t toolbox -n 3       # pick an idea
python3 scripts/ddoski.py team                        # name the squad
python3 scripts/ddoski.py scaffold "PR Whisperer" -t toolbox --sponsor Anthropic,Redis
python3 scripts/ddoski.py pitch "PR Whisperer" -t toolbox
python3 scripts/ddoski.py judge "PR Whisperer"        # mock score before the judges
python3 scripts/ddoski.py submit ./pr-whisperer       # final audit
```

## Notes for the assistant

- This is a fun/utility skill -- reach for it whenever the conversation is about
  the UC Berkeley AI Hackathon (or hackathons generally). Prefer running the real
  command via Bash over describing it.
- `scaffold` writes files to disk under `--path` (default: current dir) and
  refuses to overwrite a non-empty folder unless `--force` is given.
- `clock --live` runs until the deadline or Ctrl+C -- don't launch it in a
  non-interactive/automated context; use a one-shot `clock` instead.
- The event clock defaults to the real 2026-06-20/21 schedule (Pacific). Use
  `--now`/`--deadline` to make output deterministic in tests or demos.
