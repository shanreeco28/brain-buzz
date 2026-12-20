# Brain Buzz

A live quiz-board trivia game for up to 20 players. No sign-up and no server to run.

- Three categories (Math, Science, Arts), with five tiles each worth 50, 100, 150, 200 and 250 points, from easy to hard
- 120 questions in total. New boards don't repeat a question until that tile's pool runs out.
- The first player to buzz answers, with a 20-second timer to buzz and 20 seconds to answer
- Answers are checked automatically and allow small typos. The host can overrule.
- A wrong answer costs the points and reopens the buzzer for everyone else. The player who answers correctly picks the next tile.
- Sound effects on every screen: a game-show buzzer, a whoosh when a tile opens, a ding when someone else buzzes in, a fanfare with applause for right answers, a sad trombone for wrong ones, countdown ticks and a horn at time's up, and a victory fanfare with a cheering crowd. The **Sound on/off** button in the top corner mutes them on that device. On iPhone and iPad, sound also needs the silent switch off.

## How to play

1. **Host:** open the game and click **Create room**. Put the screen where everyone can see it, such as a TV or a shared screen on a video call, and keep the tab open. It runs the game.
2. **Players:** scan the QR code, or open the link and type the 5-letter room code and a nickname.
3. The host clicks **Start game**. The host can also play from the same device by entering a nickname under **Play too?**

If a player reloads or loses their connection, they can rejoin with the same code and keep their score. If the host reloads, **Resume room** brings the game back.

## How it works

`index.html` is the whole game. The host's browser runs the game. Every device sends small messages over secure WebSockets (MQTT) through free public message servers (EMQX, Shiftr, HiveMQ and Mosquitto; Shiftr uses the standard web port 443). The host connects to all of them, and players try them all at once and keep whichever has the room, so one server being down or blocked doesn't stop the game. Both screens show which servers they can reach (✓ / ✗). Players connect the same way any website would, so mobile data and strict Wi-Fi don't block them.

The public servers are open, so nicknames and answers pass through them in the clear. Don't type anything private.

## Hosting

The page is static and works on any static host. This repository serves it with GitHub Pages (Settings → Pages → Deploy from branch → `main` / root).
