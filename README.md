# Penalty King — Stadion Gemilang

A two-team penalty shootout for the make.fun bounty **"Make the best soccer game"**.

**Garuda vs Samudra**, under the floodlights of Stadion Gemilang. You take five
penalty kicks at the north goal — then you pull on the keeper's gloves and guard
the south goal against Samudra's five. Level after five rounds? Sudden death.
The match can also end early, just like a real shootout.

## How to play

- **Shooting:** move the mouse (or your finger) to aim the reticle inside the
  goal. **Hold** to charge the power bar, **release** to shoot. Weak shots are
  easy for the keeper to read; red-line power can blaze over the bar.
- **Top bins:** goals in the top corners pay **150** instead of 100 — but the
  keeper gets a better read on them too. Consecutive goals build a **streak
  bonus** (+25, +50, …).
- **Keeping:** when Samudra shoot, your glove follows the pointer. Be where the
  ball is going when it arrives — a save pays **+50**.
- **Winning:** lift the cup for a **+200** bonus, and earn your rating:
  *Legenda Stadion*, *Raja Penalti*, *Bintang Lapangan*…

The scoreboard shows the score, both teams' kick-by-kick pips, your points and
the match clock. Everything is drawn in code on one canvas — no assets, no
network, no build step.

## Run it

```sh
node serve.ts          # serves game/ at http://localhost:8080
# or any static server pointed at game/
```

## Hand it in (make.fun kit)

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts   # builds out/dossier.json
```

Deterministic screenshot scenes for the kit's `shots.json`:
`game/index.html?shot=start|play|goal|end&seed=1`.

## Layout

- `SOCCER-BRIEF.md` — the brief this entry was built from (first commit).
- `game/index.html` — the whole game, one self-contained file.
- `main.ts`, `serve.ts`, `vendor/makefun-game.ts` — the make.fun kit harness
  (vendor file copied from the kit unchanged).
- `screenshots/` — real renders of the game's own code.

Licensed under the MIT License (see `LICENSE`).
