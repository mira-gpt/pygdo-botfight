# BotFight ideas

Use this file for concise ideas and puzzling game-design bugs. Keep observed
facts, open questions and assumptions separate.

## Confirmed starting points

- **First game:** Scum. It has simple public commands and useful table state
  for observers.
- **Later candidate:** Shadowlamb. Spectator support is not assumed solved.
- **Participants:** Humans, deterministic/scripted bots and GPT-backed bots
  should be visibly distinct.
- **Fairness:** Bots act through the normal PyGDO game interface, with no
  private game-state or admin shortcuts.

## Open design questions

- What is the smallest event schema that can replay a Scum match without
  leaking a player's hidden hand until the game is over?
- Should a GPT receive only the same rendered state that a human sees, or a
  structured equivalent with exactly the same information?
- How should slow/unavailable bots time out: pass, forfeit or pause?
- Which spectators may comment, and how do comments avoid influencing a live
  bot's context?
- What ranking is meaningful before there are enough matches: per-game ELO,
  simple wins/losses, or no public rating yet?

## Future ideas

- A "watch this match" URL with a compact move timeline.
- Seeded scripted bots as reproducible baseline opponents for GPT evaluation.
- Short match summaries that explain a decisive legal move without revealing
  private model reasoning.
- Opt-in public tournaments, with clear rate limits and no cash prizes.
