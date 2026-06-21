# 🐻 Ddoski's Hackathon Companion

A fun, zero-dependency terminal sidekick for the **[UC Berkeley AI Hackathon 2026](https://aihackberkeley.org/)**.
Pure Python 3 standard library, pure ANSI color, runnable the instant you clone it.

```
     (\_/)                 (\_/)
      ) (                   ) (
     (   )                 (   )
  .-------------------------.
  |                         |
  |       o  ( w )  o       |
  |                         |
  |      \___________/      |
  '-------------------------'
       D  D  O  S  K  I
```

## Install as a Claude Code plugin

This repo doubles as a Claude Code plugin + single-plugin marketplace. **One line
in your terminal:**

```bash
claude plugin marketplace add LuizFelipeBarbosa/ddoski-companion-plugin && claude plugin install ddoski-companion-plugin@ddoski-marketplace
```

Already inside Claude Code? Use the two slash commands instead:

```text
/plugin marketplace add LuizFelipeBarbosa/ddoski-companion-plugin
/plugin install ddoski-companion-plugin@ddoski-marketplace
```

Then invoke it — or just mention the hackathon and Claude auto-triggers it:

```text
/ddoski-companion-plugin:ddoski-companion
```

Requires **Python 3.8+** (`python3 --version`). No pip, no API keys. Prefer the raw
CLI instead? `git clone` and skip to **Quick start** below.

## Quick start

```bash
python3 scripts/ddoski.py            # banner + live countdown + command map
python3 scripts/ddoski.py spark      # generate a track-aware project idea
python3 scripts/ddoski.py hype Sam   # hype up a teammate
```

No `pip install`. No API keys. Add `--no-color` anywhere for plain text.

## What's inside

| | Command | |
|---|---|---|
| ⏱ | `clock` | Live countdown to the Devpost lock — color-shifting urgency bar, checkpoints, Ddoski narration that escalates from chill to panic. `--live` to pin it. |
| ⏱ | `fuel` | A micro-break + which sponsor booths are worth hitting *right now* given the time left. |
| 💡 | `spark` | Track-aware idea generator: problem × build × twist × sponsor stack, with a feasibility verdict. |
| 💡 | `team` | Team-name generator, each candidate ranked by a deterministic "vibe score". |
| 💡 | `scaffold` | Writes a **real** project folder (README, runnable `main.py`, `.env.example`, Devpost checklist, `.gitignore`). |
| 🎤 | `pitch` | A timed 60-second demo script + the 3 questions judges always ask. `--chaos` for a mad-lib. |
| 🎤 | `judge` | A deterministic mock-judge: scores, a tier, and a roast. Same name → same score, so teams can duel. |
| 🎤 | `submit` | Audits your project folder against Devpost + track requirements. |
| 🎮 | `bingo` | A 5×5 hacker-bingo card of real event in-jokes, Ddoski as the free space. |
| 🎮 | `fortune` | A hacker fortune cookie + a lucky sponsor and lucky track. |
| 🎮 | `hype` | Big ASCII Ddoski + a personalized hype blast. |

## The deterministic "fate" engine

Everything that scores or builds from a *name* is seeded by a SHA-256 hash of
that name, so the **same name always gives the same result**. It feels like
destiny — and makes mock-judge leaderboards fair.

```bash
python3 scripts/ddoski.py judge "404 Team Not Found"   # always the same score
python3 scripts/ddoski.py team --vibe "Stochastic Parrots of Berkeley"
```

## Demo it any time

The clock defaults to the real June 20–21, 2026 schedule (Pacific). To replay it
on any other day:

```bash
python3 scripts/ddoski.py clock --now "2026-06-21 03:00"   # 3am crunch energy
```

---

Built for the hackers of the world's largest AI hackathon.
*Innovate. Collaborate. Redefine. The Future of AI.* 🐻
