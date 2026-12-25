# Darts scoreboards: Cricket and 301

A scoreboard for cricket darts with 2, 3 or 4 players (switch at the top). One page, no dependencies, works offline once loaded.

Open it at https://reppokaarel-droid.github.io/cricket-darts/ and use Share → Add to Home Screen to install it.

When you change any file, bump `VERSION` in `sw.js` so installed copies update.

## 301

`x01.html` is a 301/501 scoreboard for 1 to 4 players. Tap Single, Double or Treble, then the number, once per dart, or type a turn total. It has options for Double in and Double out, checkout hints, bust handling, averages, legs and undo. The Cricket | 301 switch at the top moves between the two games.

## 0 to 301 and 0 to 501

`up.html?to=301` and `up.html?to=501` count up from 0. Landing exactly on the target wins. Going past it counts the extra back down (at 290, a 20 lands on 292). Each target keeps its own saved game.

## Killer

`killer.html`, for 2 to 8 players. Each game starts with every player throwing one dart with their weak hand: the number it hits is theirs. Hit the double of your own number to become a Killer. As a Killer, hit other players' doubles to take their lives. The last player left wins. The settings cover 3 or 5 lives, becoming a Killer by your own double or by 3 hits, doubles-only or any-hit damage, and whether a Killer hitting their own number loses a life.
