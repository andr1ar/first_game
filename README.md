# Lava Blast

A puzzle game built with Python. Place your pieces, clear rows , and dont let the lava rise.

## How it works

- Every 5 turns, the lava rises by one level.
- Clearing a complete row or column pushes the lava back slightly.
- Clearing the whole board makes the lava back down fully.

## Power ups

A power up is granted every few rounds (a round is one set of 3 pieces). Use it with the button under the pieces.

- Freeze: stops the lava for 5 piece placements. The lava turns ice blue while frozen, and the wave animation, score gain and title glow pause.
- Bomb: blows up part of the board with an explosion animation. You can cancel it before using it.
- Rewind: goes back in time.
- Purple: blows up 2 rows (vertical and horizontal).
- snap: blows away half of the pieces on your grid.

## Controls

For testing purposes there are 6 controls (1,2,3,4,5 and 6) each control gives you a specific power up.

## Files

- `main.py`: the game
- `animation.py`: animations
- `*.wav` / `*.mp3`: sound effects
- `highscore.txt`: your saved high score
