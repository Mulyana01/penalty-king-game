# Brief — Make.fun Bounty "Make the best soccer game" ($100, free entry)

- Ordered by: CEO (Mulyana) directly, main chat, Mon 7 Dec 2026 06:31 WIB ("Gas, ikuti soccer game $100 malam ini")
- Bounty opens: 7 Dec 2026 23:00 WIB; deadline: 8 Dec 2026 23:00 WIB
- Account: make.fun @irsyad-mp; GitHub Mulyana01
- This brief is the FIRST file of the entry (brief-file-first rule: the repo's first writer must be a session lineaged to a user-typed turn — this brief is written by Milo's main session from the CEO's own message above).

## What wins on make.fun (from our winner studies)

- Static browser game, single repo, opens instantly, no build step, no backend.
- Judged heavily from screenshots: the first screen must look like a real, polished game — stadium, crowd, floodlights, rich colors — not a grey prototype.
- Instant fun: playable within 3 seconds, one clear mechanic, juicy feedback (particles, screen shake, confetti, score popups).
- Complete loop: start screen → play → score/lives → game over screen with final score + play again.

## Game concept: "Penalty King — Stadion Gemilang"

A penalty-shootout game, the most instantly readable soccer fantasy:

- Player takes 10 penalty kicks against an AI keeper.
- Aim: a moving target reticle / drag-or-click to pick the shot corner; power grows while holding.
- Keeper dives with readable-but-not-perfect AI (reaction delay + prediction error), so scoring feels earned.
- Goals trigger confetti + crowd roar visual pulse + "GOOOL!" banner; saves and misses have their own animations.
- Score system: goals × points, streak bonus for consecutive goals, top-corner shots worth more ("Top Bins +2").
- Difficulty ramps: keeper gets faster each round; target zones shrink slightly.
- End screen: final score, best streak, rating title (e.g. "Legenda Stadion"), Play Again button.
- Extras for screenshot beauty: gradient night-stadium sky, floodlight glow, animated crowd dots, grass stripes, ball shadow physics, net ripple on goal.

## Tech constraints

- One self-contained `index.html` (inline CSS/JS, canvas-based) at repo root; may add `README.md`. No external assets, no CDNs that can fail; draw everything in code (vector/canvas art).
- Must run from a plain static server / GitHub Pages with zero console errors.
- Mouse + touch both work (click/tap to shoot is enough; drag-aim is a bonus).
- Performance: requestAnimationFrame, capped particles, no memory leaks across restarts.

## Deliverables

1. GitHub repo under Mulyana01 (name: `penalty-king-game` unless taken), first commit = this brief, then the game.
2. Local build copy in this folder.
3. At least 2 screenshots (title screen + mid-gameplay goal moment) saved in this folder for the submission.
4. Submission to make.fun via the established API flow once the bounty opens (23:00 WIB), reporting the claim/submission details back.
