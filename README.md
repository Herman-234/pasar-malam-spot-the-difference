# 🌙 Pasar Malam Terakhir — 12 Stall, 96 Perbedaan, 8 Penjaga, 18 Alat Bantu

[![make.fun · best-spot-the-difference-game-20261215-0400](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/Herman-234/pasar-malam-spot-the-difference/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/Herman-234/pasar-malam-spot-the-difference/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)

Entry for the make.fun bounty **“Make the best spot the difference game”**:
https://make.fun/bounty/best-spot-the-difference-game-20261215-0400

## The hook

One last night at an Indonesian *pasar malam* (night market). The string
lights are lit, the ferris wheel turns, eight stall keepers are serving —
but something keeps quietly changing between the two pictures. A lantern
swaps colour, a cat slips away, a sign rewrites itself. Find every change
before the lamps go out.

## Content counts

- **12 stalls (levels)** — sate grill, balloon seller, rainbow ice, wooden
  toys, serabi griddle, used comics, betta fish, antique lanterns, mini
  carousel, star-fortune tent, travelling coffee cart, small dangdut stage.
- **96 structured differences** in Normal mode (12 × 8), drawn from
  **29 hand-placed scene slots** and **16 item types** (lantern, kite,
  balloon, sign, candy jar, fruit pile, teapot, books, fishbowl, clock,
  umbrella, drum, plant, cat, star, bunting) across **5 difference kinds**:
  vanished, recoloured, resized, reworded/flipped, moved.
- **8 named keepers with stories** — Mak Icih (40 years of sate), Kang Asep
  (paper windmills), Neng Sari (butterfly-pea syrup), Mang Ujang (wooden
  toys + his cat Si Belang), Bu Lastri (serabi), Pak Bimo (ex-teacher comic
  seller), Dek Rara (betta breeder saving for school), Mbah Wiryo (lanterns
  lit since 1975). Each level opens with the keeper's spoken clue.
- **18 features / tools** (below).

## 18 features

1. Side-by-side original vs. changed panels — click either one.
2. Found markers ring **both** panels with a green check badge.
3. Live “Sisa perbedaan” (differences remaining) counter.
4. Countdown timer with low-time warning colour.
5. Combo multiplier (up to ×5) for consecutive finds.
6. Mistake penalty: −5 seconds, combo reset.
7. Limited hints that pulse a dashed ring around a remaining difference.
8. Magnifier lens (M) that zooms the scene under the mouse.
9. Full keyboard play: arrow-key crosshair + Enter to mark.
10. Three difficulties (Santai 6 / Normal 8 / Sulit 10 differences).
11. 12-level stall map with completion stars.
12. Progress + best score saved in `localStorage`.
13. Daily stall seeded from the calendar date — same puzzle for everyone.
14. Keeper dialogue + story journal of all 8 characters.
15. Synthesised WebAudio sound effects (no audio files), mutable.
16. Confetti particles on every find.
17. Pause (P / button) and instant restart (R).
18. Fullscreen (F / button) and time-bonus scoring on completion.

## How to play

Open `game/index.html` in any desktop browser — it runs **fully offline
from static files** (`file://`), with zero network requests. All artwork is
drawn procedurally on `<canvas>` at runtime; there are no image assets.
Mouse: click a difference in either panel. Keyboard: arrows + Enter,
`H` hint, `M` magnifier, `P` pause, `R` restart, `N` next stall, `F`
fullscreen.

## Screenshots

`screenshots/1-start.jpg` — stall 1, nothing found yet, counter at 8.
`screenshots/2-play.jpg` — three differences ringed on both panels, counter
down to 5, combo running.
`screenshots/3-end.jpg` — later stall nearly cleared, one difference left.

## License

MIT — see `LICENSE`.
