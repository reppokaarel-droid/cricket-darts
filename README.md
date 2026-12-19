# Cricket darts scoreboard

A scoreboard for cricket darts with 2, 3 or 4 players (switch at the top). One page, no dependencies, works offline once loaded.

Open it at https://reppokaarel-droid.github.io/cricket-darts/ and use Share → Add to Home Screen to install it.

When you change any file, bump `VERSION` in `sw.js` so installed copies update.

## TV view

On the iPad, tap **TV**, then **Turn on live TV**. On a laptop or TV box, open the address it shows (`tv.html#CODE`) in a browser. A laptop can then cast the tab to a Chromecast. The iPad publishes the board as a retained MQTT message on the free public broker `broker.emqx.io` (secure WebSocket, port 8084), under the topic `cricketdarts/CODE`. `tv.html` subscribes to that topic, so a TV page opened late still gets the current board. No account is needed. The broker echoes each update back to the iPad, which is how the iPad confirms that an update arrived. The browser MQTT client is Eclipse Paho (`paho-mqtt.js`, EPL/EDL licence).
