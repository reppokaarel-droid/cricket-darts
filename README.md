# Darts scoreboards: Cricket and 301

A scoreboard for cricket darts with 2, 3 or 4 players (switch at the top). One page, no dependencies, works offline once loaded.

Open it at https://reppokaarel-droid.github.io/cricket-darts/ and use Share → Add to Home Screen to install it.

When you change any file, bump `VERSION` in `sw.js` so installed copies update.

## 301

`x01.html` is a 301/501 scoreboard for 1 to 4 players. Tap Single, Double or Treble, then the number, once per dart, or type a turn total. It has options for Double in and Double out, checkout hints, bust handling, averages, legs and undo. The Cricket | 301 switch at the top moves between the two games.

## TV view

On the iPad, tap **TV**, then **Turn on live TV**. On a laptop or TV box, open the address it shows (`tv.html#CODE`) in a browser. A laptop can then cast the tab to a Chromecast. The iPad publishes the board as a retained MQTT message on the free public broker `broker.emqx.io` (secure WebSocket, port 8084), under the topic `cricketdarts/CODE`. `tv.html` subscribes to that topic, so a TV page opened late still gets the current board. No account is needed. The broker echoes each update back to the iPad, which is how the iPad confirms that an update arrived. The browser MQTT client is Eclipse Paho (`paho-mqtt.js`, EPL/EDL licence).
