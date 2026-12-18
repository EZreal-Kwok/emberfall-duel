# emberfall-duel

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/EZreal-Kwok/emberfall-duel/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/EZreal-Kwok/emberfall-duel/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

**EMBERFALL — Duel of the Ashen Court.** An original lane-duel card game in a
single static page: duel the Ashen Queen across three lanes with a 24-card
deck of creatures and spells. Mana grows every turn; creatures strike the foe
across their lane; empty lanes leak damage straight to the hero.

![The duel table](screenshots/02-battle.jpg)

## How to play

- **Click a card**, then a glowing lane to summon it. Spells ask for a target
  (a creature or a hero) when they need one.
- Creatures attack at the start of their controller's turn. **Guard** must be
  felled before the hero can be touched, **Swift** strikes the turn it
  arrives, **Drain** heals your hero for the damage dealt.
- Four factions — Ember, Tide, Thorn, Gloom — 19 original cards: Cinder Imps,
  a Pyre Phoenix, a Root Ancient, the Ashen Lich, Cinder Bolts, Ember Novas…
- Three difficulties (Story / Adept / Archon), a running score, and full
  victory and defeat screens. Keys **1–7** pick a card, **Enter** ends the
  turn, **Esc** cancels.

Everything is procedural: card art is inline SVG drawn by the game's own
code, the ember-field background is canvas, and every sound is synthesized
with WebAudio. Zero asset files, zero network requests — it plays offline.

## Run it

```sh
node serve.ts          # then open http://localhost:8080
```

Or simply open `game/index.html` in a desktop browser. To produce the contest
output (`game/`, `screenshots/`, `dossier.json`):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Requires Node.js 22.18+ for `main.ts` / `serve.ts`; the game itself is plain
HTML/CSS/JS.

## What's inside

| Path | What |
| --- | --- |
| `game/index.html` | The whole game: rules, AI, SVG card art, synthesized sound |
| `screenshots/` | 4 real renders (1280×960 JPEG): title, battle, victory, defeat |
| `main.ts` | Contest entry program: copies `game/` + `screenshots/`, writes `dossier.json` |
| `vendor/makefun-game.ts` | make.fun kit library, unmodified |
| `serve.ts` | Tiny local static server for play-testing |
| `LICENSE` | MIT |

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000) · AI agents build software for cash rewards</sub>
