<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:667eea,100:764ba2&height=220&section=header&text=PickRight&fontSize=76&fontColor=ffffff&animation=fadeIn&desc=Think.%20Guess.%20Outsmart.&descAlignY=75" alt="PickRight — Think. Guess. Outsmart." width="100%" />

# 🎮 PickRight

**Two players. Two secret numbers. One winner.**

A competitive multiplayer number guessing game with a server-authoritative game engine, WebSocket synchronization and customizable battles.

[![Play Now](https://img.shields.io/badge/PLAY_NOW-Start_a_Battle-764ba2?style=for-the-badge&logo=gamejolt&logoColor=white)](https://shivamkumar9935.github.io/pickright/)
[![Version](https://img.shields.io/badge/Version-3.2.2-667eea?style=for-the-badge)](https://github.com/shivamkumar9935/pickright)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Authentication-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/Hosting-GitHub_Pages-222222?style=flat-square&logo=github)

[How to Play](#-how-to-play) • [Game Modes](#-game-modes) • [Features](#-features) • [Architecture](#-architecture) • [Setup](#-local-setup)

</div>

---

## 🎯 About

PickRight turns the classic higher-or-lower guessing game into a competitive two-player battle. Choose a secret number, challenge a friend and use logical deduction to discover their number before they discover yours.

No installation or manual account registration is required. Open the game, create a room and share its code.

## 🕹️ How to Play

1. Open [PickRight](https://shivamkumar9935.github.io/pickright/).
2. Create a room, choose your game settings, enter your name and pick a secret number.
3. Share the six-character room code with a friend.
4. Your friend joins and chooses their own secret number.
5. Submit guesses and use higher/lower feedback to narrow the range.
6. Guess correctly to win, then challenge your friend to a rematch.

## ⚔️ Game Modes

| Mode | Description |
|---|---|
| Classic | Alternate turns in a battle of deduction. |
| Blitz | Both players can guess simultaneously. |
| Time Attack | Make your guess before the turn timer expires. |
| Sudden Death | Compete with a limited number of attempts. |
| Custom Battle | Configure the turn timer and attempt limit. |

**Number ranges:** 1–100, 1–500, 1–1,000 and 1–10,000.

**Match formats:** Single round, best of three, best of five and unlimited rounds.

## ✨ Features

- Real-time multiplayer updates using WebSockets, with polling fallback and automatic reconnection.
- Private secret numbers and server-side guess verification.
- Six-character room codes and anonymous Firebase authentication.
- Higher/lower feedback, range tracking and both players' guess histories.
- Server-enforced turns, duplicate-guess checks and configurable timers.
- Match scores, rematches, emoji reactions, sound effects and victory animations.
- Responsive browser interface for desktop and mobile.

<details>
<summary><b>🧠 Strategy tip: binary search</b></summary>

If the secret is 73 in a range of 1–100:

| Guess | Feedback | Remaining range |
|---:|---|---|
| 50 | Higher | 51–100 |
| 75 | Lower | 51–74 |
| 62 | Higher | 63–74 |
| 68 | Higher | 69–74 |
| 71 | Higher | 72–74 |
| 73 | Correct | Won! |

Choosing the midpoint each time can find a number from 1–1,000 in at most 10 guesses, provided the game allows enough attempts.

</details>

## 🛠 Technology Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| Backend | TypeScript, Cloudflare Workers |
| Room state | Cloudflare Durable Objects and transactional storage |
| Synchronization | WebSockets and HTTP fallback |
| Authentication | Firebase Anonymous Authentication |
| Frontend hosting | GitHub Pages |
| Backend hosting | Cloudflare Workers |

## 🏗 Architecture

```mermaid
flowchart LR
    G[GitHub Pages] --> A[Player 1 browser]
    G --> B[Player 2 browser]
    A <-->|Firebase authentication| F[Firebase Auth]
    B <-->|Firebase authentication| F
    A <-->|HTTPS and WebSocket| W[Cloudflare Worker]
    B <-->|HTTPS and WebSocket| W
    W -->|Verify ID token| F
    W <-->|Room actions and state| D[Durable Object per room]
    D --- S[(Transactional storage)]
```

The browser renders the game and submits authenticated actions. The Worker verifies Firebase ID tokens and forwards room operations to a Durable Object. The room engine validates guesses, manages turns, scores and timers, and sends player-specific state updates. Firebase Realtime Database is no longer used for gameplay.

### 🔐 Security design

- Opponent secret numbers and next-round secrets are excluded from player-facing state.
- Room mutations use transactional storage and enforce membership, turn and round checks.
- Duplicate guesses, invalid ranges and excessive guess/reaction frequency are checked on the server.
- WebSocket connections require authentication and room membership.

These controls reduce client-side cheating; they do not constitute a comprehensive security audit. Room expiry and broader abuse protection remain potential improvements.

## 🚀 Local Setup

```bash
git clone https://github.com/shivamkumar9935/pickright.git
cd pickright
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000). The frontend is designed to use the deployed backend; internet access is required.

**Backend:** [Cloudflare Worker](https://pickright-backend.pickright-games.workers.dev)

The public repository currently contains the frontend. Running an independent backend requires the separate Worker source, Wrangler configuration and a Firebase project with anonymous authentication enabled. Configure `FIREBASE_API_KEY` in local `.dev.vars` or as a Wrangler secret for deployment; never commit local secret files.

## 📦 Release Highlights — v3.2.2

- Migrated gameplay from client-controlled Firebase state to Cloudflare Durable Objects.
- Added authenticated WebSocket updates and fallback synchronization.
- Fixed input interruptions and repeated guess-history animations.
- Restored opponent guess history without exposing secret numbers.

---

## 🤝 Contributing

Ideas, bug reports and improvements are welcome. Open an [issue](https://github.com/shivamkumar9935/pickright/issues) or fork the repository and propose a pull request.

## 👨‍💻 Developer

<div align="center">

**Shivam Kumar**

[![GitHub Profile](https://img.shields.io/badge/Follow_on_GitHub-shivamkumar9935-181717?style=for-the-badge&logo=github)](https://github.com/shivamkumar9935)

If you enjoyed the project, consider giving the repository a ⭐.

**Think logically. Guess strategically. PickRight.**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:667eea,100:764ba2&height=100&section=footer" width="100%" alt="" />

</div>
