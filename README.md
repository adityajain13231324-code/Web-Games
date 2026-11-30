# Games

Browser games I'm building. Each one lives in its own folder under `games/`, with:

- `NOTES.md`: what the game is, what's done, what's planned, known bugs and the decisions behind it. **Read this first.**
- `HOW_TO_RUN.md`: how to open or play it locally.

| Game | What it is | Tech | Hosting | Play it |
| --- | --- | --- | --- | --- |
| [`games/pixel-peek`](games/pixel-peek) | 2–8 player picture-guessing party game | Static site, PeerJS | Vercel | [gamepixelpeek.vercel.app](https://gamepixelpeek.vercel.app) |
| [`games/ultimate-tic-tac-toe`](games/ultimate-tic-tac-toe) | Ultimate Tic Tac Toe: nine small boards, one big win. Local, vs computer (3 levels) or online by room code; 7 themes, tutorial, hints, replay | Static site, PeerJS | Vercel | [bettertictactoe.vercel.app](https://bettertictactoe.vercel.app) (project to be created, see its NOTES.md) |
| [`games/liars-call`](games/liars-call) | Desi cartoon bluffing card game (Liar's Table style), 2–6 players + bots | Static site, PeerJS, PWA | Vercel | [liarscall.vercel.app](https://liarscall.vercel.app) |
| [`games/blackjack21`](games/blackjack21) | Classic casino blackjack, 1–6 players + dealer, bots with personalities, matching-bets rule | Static site, PWA | Vercel | [blackjack21-cardgame.vercel.app](https://blackjack21-cardgame.vercel.app) |
| [`games/apartment-07`](games/apartment-07) | 1–4 player co-op escape mystery | Vite + TypeScript + Phaser, Node + Colyseus server | Vercel site + Render multiplayer server | [apartment07.vercel.app](https://apartment07.vercel.app) |
| [`games/sound-doodles`](games/sound-doodles) | 2–8 player voice party game: imitate mystery sounds, friends guess; six modes, six themes | Vite + React, Node + Socket.IO server | Render (Node + WebSockets, one instance) | [sound-doodles.onrender.com](https://sound-doodles.onrender.com) |
| [`games/tiny-gods`](games/tiny-gods) | Secret-orders strategy: type plain-word orders to a town of 60 villagers, last faction standing wins; 1–4 players + bots, online or pass-and-play | Vite + PixiJS, PeerJS (WebRTC) | Vercel | [tinygods.vercel.app](https://tinygods.vercel.app) |

## Landing page

[`hub/`](hub) is the landing page that links to all seven games: **[randomwebgames.vercel.app](https://randomwebgames.vercel.app)**. It's a static site (no build step). See `hub/HOW_TO_RUN.md` for hosting.
