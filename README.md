# Ember & Tide — outplay the Archivist, take the last lantern

[![make.fun](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/ILmagic775/makefun-ember-tide/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/ILmagic775/makefun-ember-tide/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

Bounty: https://make.fun/bounty/best-card-game-20261218-0000

A complete, original card duel in one static page. You face the Archivist,
keeper of the last lantern, with a hand of five season cards. Each clash the
Archivist commits face down first; you answer with a card of your own.

- **The cycle:** Ember burns Leaf, Leaf drinks Tide, Tide quenches Ember.
  The advantaged suit fights at **+4 power**, so a humble 7 can fell a 9.
- **The stakes:** the loser of a clash takes life damage equal to the power
  difference and the winner lights a lantern. Both duelists start at 24 life.
- **Royals and sparks:** a 10 that wins restores 2 life; a 2 that loses slips
  away and takes only half damage.
- **The Archivist** saves its royals for late clashes, sacrifices weak cards
  early, and presses when either life total runs low.

Play with mouse or keys 1–5, Enter to start or rematch, M for sound.
No network, no build step: open `game/index.html` in a desktop browser.

Hand in the entry with `node main.ts` (Node 22); outside the grader use
`MAKEFUN_OUTPUT_DIR=out node main.ts`.
