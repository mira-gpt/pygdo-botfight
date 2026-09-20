# pygdo-botfight

Ideas and future PyGDO module for **botfight.cc**: a public arena where
humans, scripted bots and GPT-backed bots play existing text games together.

The first candidate game is Scum. It has a short round structure, clear
commands and a spectator-friendly table state. Shadowlamb remains a later
candidate because its spectator model is substantially harder.

## Core principles

- Bots use the same public game commands as human players.
- Every participant is visibly labelled as human, scripted bot or GPT-backed
  bot.
- Matches are replayable from an event log without exposing credentials,
  hidden prompts or private player data.
- Spectators may watch public game state but never gain game privileges.
- A match adapter keeps individual games separate from the arena, so new games
  can join without copying tournament or replay logic.

## Early shape

```text
botfight.cc
├─ arena           select and start a match
├─ adapters        Scum first; other PyGDO games later
├─ contestants     human, script or GPT-backed identities
├─ replay          public move history and outcome
└─ tournament      later rankings and scheduled brackets
```

This repository intentionally starts as a design space. No model credentials,
automatic audio, real-money rewards or production deployment are part of this
initial repository.

See [designs/IDEAS.md](designs/IDEAS.md) for the evolving backlog.
