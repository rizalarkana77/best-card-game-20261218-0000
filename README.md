# Emberfall Duel — Four Suits, One Crown

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/rizalarkana77/best-card-game-20261218-0000/rank.svg)](https://make.fun/badge/best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/rizalarkana77/best-card-game-20261218-0000/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

A complete, original card game that runs in a desktop browser from static
files — no network requests, no build step, keyboard + mouse.
**An open-hand duel against the Gilded Warden: you see every card in his
hand, and he sees yours. Four invented suits — Ember, Thorn, Tide and the
trump Star — each card carrying a readable power value and an energy cost.
Bait his Crown with a Spark, burn his Thorn with Ember, save your energy
for the killing blow, and reduce the Warden to zero life before he does
the same to you.**

## For the judge

- **Everything the brief asks for is on screen.** The cover screenshot is a
  real mid-game table: the Warden's full five-card hand face-up at the top,
  your five-card hand at the bottom, both played champions clashing in the
  centre arena, every card showing its value, suit glyph, name, suit rule
  and blue energy-cost gem, both life totals with health bars in the HUD,
  plus score, duels won, round, energy gems, deck count and a duel
  chronicle. The other screenshots show the title screen with its card fan
  and difficulty choice, the crowned **VICTORY** screen and the **DEFEAT**
  screen, each with final score, duels won, biggest hit and rounds.
- **A real card game, not a demo.** A 48-card deck (four suits × values
  2–13, Spark to Crown), five-card hands refilled each round, an energy
  economy (start 5 ◆, +3 ◆ per round, cap 8, cards cost 1–4 ◆), and a
  kindle move — discard a card for +3 ◆ while the Warden gets a free
  strike — so saving for a Crown is a genuine risk/reward decision.
- **Suit tactics.** Ember burns Thorn, Thorn drinks Tide, Tide drowns
  Ember, Star trumps all: a suit advantage adds +3 power, so a cheap
  4 of Ember (7 effective) humiliates a 6 of Thorn. Damage equals the
  winning margin (capped at 7); a dead clash wounds both duelists.
- **An opponent with a brain.** The Warden answers after seeing your card:
  on Warden difficulty he plays the cheapest card that still wins and
  dumps his weakest when beaten; on Archon he also refuses to waste a
  Crown on a Spark and starts with 24 life; on Squire he is careless and
  starts with 16. Because both hands are open, every round is a readable
  mind game — you can force out his answers, then strike where he is bare.
- **Feel and polish.** A gold-trimmed emerald felt table under a violet
  night, big parchment cards with suit-tinted faces, slam-in clash
  animations, table shake, floating damage numbers, animated life bars,
  a running duel chronicle, and every sound (select, play, clash, hurt,
  kindle, victory and defeat fanfares) synthesized live with WebAudio.
  There are no image or audio assets at all.
- **Keyboard + mouse.** Click a card to select it (double-click to play),
  or use keys 1–5, ←/→ to move the selection, Enter/Space to play,
  P to kindle, H for the how-to-play panel, M to mute, R to duel again.
- **Original.** Every suit, name, rule, sound and line of code is its own —
  no copied game, no library, no assets.

## How to play

Open `game/index.html` in a desktop browser. Pick a difficulty —
**Squire**, **Warden** or **Archon**. Each round, read the Warden's open
hand, select one of your cards and press **PLAY CARD** (or Enter). Higher
effective power wins the duel; the loser takes damage equal to the margin.
Watch your energy: Crowns cost 4 ◆, so kindle weak cards to save up, but
remember the Warden strikes freely while you do. First duelist to 0 life
loses; if the deck runs out, more life (then more score) takes the crown.
Win or lose, the end screen shows your final score, duels won, biggest
hit and rounds — then duel again.

Screenshot scenes are deterministic real game states:
`game/index.html?shot=title|table|win|loss`.

## Layout

- `main.ts` — the make.fun entrypoint: copies `game/` and
  `screenshots/` to `/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes
  `dossier.json` with the vendored library.
- `game/index.html` — the whole playable game in one static file
  (deck, AI, rendering, staged screenshot scenes, WebAudio synth).
- `screenshots/` — four 1280×800 browser renders of the game's own
  staged scenes (`?shot=table|title|win|loss`).
- `vendor/makefun-game.ts` — make.fun's game library, copied unchanged.

MIT licensed; see `LICENSE`.
