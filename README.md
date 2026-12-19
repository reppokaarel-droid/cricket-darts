# Cricket darts scoreboard

A scoreboard for cricket darts with 2, 3 or 4 players (switch at the top). One page, no dependencies, works offline once loaded.

Open it at https://reppokaarel-droid.github.io/cricket-darts/ and use Share → Add to Home Screen to install it.

When you change any file, bump `VERSION` in `sw.js` so installed copies update.

## TV view

On the iPad, tap **TV**, then **Turn on live TV**. On a laptop, open the address it shows (`tv.html#CODE`) in Chrome and cast the tab to the TV. The iPad posts the board to the public relay ntfy.sh under a random topic, and `tv.html` listens to it. No account is needed.
