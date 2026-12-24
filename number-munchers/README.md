# 🟩 Livy's Number Munchers

A kid-friendly take on the classic *Number Munchers*, built for Livy (age 8) to play
on an iPhone or iPad. One self-contained `game.html` — no libraries, no server, no internet.

## How to play

- **Move** the green muncher with the arrow buttons, by swiping, or by tapping a square next to you.
- **Stand on a number** and tap the big yellow **MUNCH** button to eat it.
  (Tapping the square you're already on works too.)
- Only munch numbers that match the yellow banner at the top. A wrong munch costs a heart ❤️.
- Eat every right answer on the board to clear the level.
- **Troggles** 👾 wander in from level 2 onwards. Bumping into one costs a heart,
  and the muncher hops back to the middle.
- 3 hearts to start, a bonus heart every couple of levels, up to 5.

## The maths it practises

| Level | Rule |
|-------|------|
| 1 | Even numbers |
| 2 | Odd numbers |
| 3 | Anything that equals 10 (addition) |
| 4 | Count by 5s |
| 5 | Numbers less than 20 |
| 6 | Anything that equals 12 (addition) |
| 7 | Count by 10s |
| 8 | Count by 3s |
| 9 | Anything that equals 10 (subtraction) |
| 10 | Numbers more than 50 |
| 11 | Count by 4s |
| 12 | Anything that equals 15 (addition) |

After level 12 the rules loop round again, with the full three Troggles on the board.

## Running it

Open `game.html` in any browser, or AirDrop it to the iPhone and open it in Safari.
Add it to the Home Screen for a full-screen, app-like game.

## Notes for whoever picks this up next

- Same shape as `sandwich-shop-tycoon`: a 500×900 design canvas scaled to fit the
  screen, `devicePixelRatio` handling for crisp retina text, `pointerdown` for touch.
- Everything lives in one IIFE in `game.html`. New rules go in the `RULES` array —
  each rule just needs a `label`, a `right()` and a `wrong()`.
- Difficulty is deliberately gentle and capped: Troggles stop at three and never
  get faster than one step per 0.85s.
- Best score is kept in `localStorage`, and the 🔊 button in the bottom-left corner mutes it.
