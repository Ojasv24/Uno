# OUNO

**A real-time multiplayer UNO-style card game for 2 to 5 players.** Built with Flutter and Go, talking over GraphQL subscriptions. No sign-up: create a room, share the link, play.

### 🎮 [Play in your browser](https://unoweb-a8cb2.web.app/) &nbsp;·&nbsp; 📱 [Download for Android (APK)](https://github.com/Ojasv24/Uno/releases/latest/download/ouno.apk)

![OUNO home screen](docs/screenshots/home.png)

## Screenshots

| Your turn: the cards you can play light up | Tap once to lift a card, tap again to play it |
|---|---|
| ![Four players at the table, with the playable cards highlighted](docs/screenshots/your-turn.png) | ![A lifted red 7 with a "Tap to play" hint](docs/screenshots/play-card.png) |

| Open an invite link and pick a name | Everyone meets in the room, then anyone can start |
|---|---|
| ![Joining room 3937 from an invite link](docs/screenshots/invite.png) | ![The room with four players and the Start Game button](docs/screenshots/lobby.png) |

| How to play, built in | On a phone |
|---|---|
| ![The rules sheet](docs/screenshots/how-to-play.png) | ![The game table on a phone held sideways](docs/screenshots/mobile-game.png) |

<p align="center"><img src="docs/screenshots/mobile-home.png" width="280" alt="The home screen on a phone"></p>

## Features

- **Play with friends in seconds**: create a room and share its link or 4-letter code. No accounts.
- **Real time**: every move reaches every player at once over a WebSocket (GraphQL subscriptions).
- **2 to 5 players** around an animated table: cards are dealt, flown and flipped, and a ring around the pile shows the colour to match and the direction of play.
- **All the action cards**: Skip, Reverse, +2 (stackable), Wild and Wild +4 with a colour picker.
- **Helpful while you play**: cards you can play glow, and the deck tells you when you have to draw.
- **Drop-outs handled**: if you lose connection, join again with the same name within 3 minutes to get your seat back. After that you leave the game, your cards go back into the deck, and the last player left wins.
- **Works on phones**: touch-friendly layout, swipe through a long hand.
- **Sound**: separate switches for the music and the sound effects.

## Android app

Download [`ouno.apk`](https://github.com/Ojasv24/Uno/releases/latest/download/ouno.apk) from the [latest release](https://github.com/Ojasv24/Uno/releases/latest) on your phone and open it. Android may ask you to allow installing apps from your browser. Players on the app and in the browser can play in the same room.

## How to play

1. Enter a name and **Create room**, then send the invite link to your friends.
2. When everyone is in, start the game. Everyone gets 7 cards.
3. On your turn, play a card that matches the top card by **colour or number**. Tap a card to lift it, tap again to play.
4. Nothing to play? Tap the deck to draw a card, then play it or keep it.
5. The first player to empty their hand wins.

## How it is built

| Part | Stack | Code |
|---|---|---|
| Web app (current UI) | Flutter web (CanvasKit), Riverpod, flutter_hooks, graphql_flutter | [Ojasv24/uno_flutter_ui2](https://github.com/Ojasv24/uno_flutter_ui2) |
| Game server | Go, gqlgen (GraphQL queries, mutations and subscriptions), chi, JWT player tokens | [Ojasv24/Uno_Server](https://github.com/Ojasv24/Uno_Server) |
| First version | Flutter app and Go server | [`Uno_Flutter/`](Uno_Flutter) and [`Uno_Server/`](Uno_Server) in this repo |

Rooms and games live in the server's memory. Each player holds a signed token for their seat, and the server pushes the new game state to every player in the room after each move.

## Run it yourself

See the README in [Ojasv24/Uno_Server](https://github.com/Ojasv24/Uno_Server) to start the server, and in [Ojasv24/uno_flutter_ui2](https://github.com/Ojasv24/uno_flutter_ui2) to build the web app against it.

---

Made with ❤️ by [Ojasv](https://ojasv-rathore.web.app/)
