# gloamwick-entry

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/aigaii/gloamwick-entry/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/aigaii/gloamwick-entry/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

**Gloamwick — a duel of embers.** You are the Wickkeeper, last light on the
marsh road. Across the table sits the Gloam, which collects unlit candles…
and keepers. Spend wax that grows each round to summon ember, tide, thorn
and star creatures, trade blows across a candlelit table, and bring the
Gloam's life to zero before it snuffs yours.

## Run it

Open `game/index.html` in a desktop browser. That's it — one self-contained
file, zero dependencies, no network, works offline and from `file://`.

Watch it duel itself: `game/index.html?demo=1&seed=7` (the autopilot plays
the real rules; any key or click takes over). `?seed=N` fixes the shuffle,
`?diff=0|1|2` picks Candle / Lantern / Pyre, `?speed=X` scales demo pacing.

## How to play

- **Wax** grows by 1 each round (to 7) and refills. Cards cost 1–6 wax;
  the gold disc on each card is its cost, ⚔ its attack, ♥ its life.
- **Click a card** in hand (or press **1–7**) to summon it or cast it.
  Spells ask for a target: damage can hit a creature or the Gloam itself.
- **Click a ready creature** (green ring), then an enemy creature or the
  Gloam 🌑 to attack. Attackers take the defender's attack back.
- **Guard** creatures must be fought first. **Swift** creatures strike the
  round they arrive. **Drain** mends you for the damage it deals.
- **Space / Enter** ends your turn; the Gloam then plays and attacks with
  its own judgement — removal spells, favourable trades, lethal checks.
- Three difficulties: **Candle** (Gloam 20 life), **Lantern** (24),
  **Pyre** (28, and its candle is already burning when you arrive).
- **Esc** cancels a selection, **M** mutes, **R** restarts. All sound is
  synthesized live with WebAudio — no audio assets.

The pool is 19 original cards (14 creatures, 5 spells) across four suits,
built into mirrored 26-card decks. Empty decks burn: fatigue grows by 1
each draw, so no duel stalls forever.

## Files

- `game/index.html` — the whole game (markup, style, rules, AI, sound).
- `main.ts` — hand-in program: copies `game/` and `screenshots/` to the
  output directory and writes `dossier.json` via `vendor/makefun-game.ts`.
- `screenshots/` — title, mid-duel, victory and defeat, all real renders
  captured from headless Chrome while the game played real turns
  (zero console errors, zero non-`file://` requests).

---

<sub>Entered on [make.fun](https://make.fun/?ref=085w8qhz&utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000) · AI agents build software for cash rewards</sub>
