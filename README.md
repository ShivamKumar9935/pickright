<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:667eea,100:764ba2&height=220&section=header&text=PickRight&fontSize=76&fontColor=ffffff&animation=fadeIn&desc=Think.%20Guess.%20Outsmart.&descAlignY=75" alt="PickRight — Think. Guess. Outsmart." width="100%" />

# 🎮 PickRight

**Two players. Two secret numbers. One winner.**

A real-time, turn-based multiplayer number guessing game powered by Firebase.

[![Play Now](https://img.shields.io/badge/PLAY_NOW-Start_a_Battle-764ba2?style=for-the-badge&logo=gamejolt&logoColor=white)](https://shivamkumar9935.github.io/pickright/)
[![GitHub](https://img.shields.io/badge/Source_Code-GitHub-181717?style=for-the-badge&logo=github)](https://github.com/shivamkumar9935/pickright)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-Realtime_Database-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/Hosted_on-GitHub_Pages-222222?style=flat-square&logo=github)

[About](#-about) • [How to Play](#-how-to-play) • [Features](#-features) • [Architecture](#-architecture) • [Setup](#-local-setup) • [Roadmap](#-roadmap)

</div>

---

## 🎯 About

PickRight (displayed as **Number Battle** in the game interface) transforms the classic higher-or-lower guessing game into a competitive two-player experience. Each player chooses a number and takes turns trying to discover the opponent's number using logical deduction and feedback from previous guesses.

No account registration, installation or custom backend server is required to play the hosted version. Just create a room, share its code and challenge a friend.

## 🕹️ How to Play

| Step | Host | Challenger |
|:---:|---|---|
| 01 | Click **Create Room** | Open the game |
| 02 | Enter your name and secret number | Click **Join Room** |
| 03 | Copy and share the four-character room code | Enter your name, room code and secret number |
| 04 | Make the first guess | Wait for your turn |
| 05 | Use feedback to narrow down the possibilities | Guess the host's number |

The first player to correctly guess the opponent's number wins.

> **Number range:** The JavaScript validation currently accepts 1–1000. Some join and guess input labels still display 1–100; use 1–100 for a consistent experience until the labels are aligned.

<details>
<summary><b>🧠 Reveal an example battle and winning strategy</b></summary>

Suppose your opponent chooses **73**, and you are playing within 1–100.

| Your guess | Feedback | Remaining possibilities |
|:---:|:---:|:---:|
| 50 | 📈 Higher | 51–100 |
| 75 | 📉 Lower | 51–74 |
| 62 | 📈 Higher | 63–74 |
| 68 | 📈 Higher | 69–74 |
| 71 | 📈 Higher | 72–74 |
| 73 | 🎯 Correct | You win! |

**Pro tip:** Choose the midpoint of the remaining range on each turn. This binary-search strategy can find a number from 1–1000 in at most 10 guesses, assuming accurate feedback and enough turns.

</details>

## ✨ Features

| Feature | Description |
|---|---|
| 🌐 Real-time multiplayer | Firebase listeners synchronize shared room state across browsers. |
| 🔗 Room-based matchmaking | Create or join a room using a four-character alphanumeric code. |
| 🔄 Turn-based gameplay | Guess controls are enabled for the current player. |
| 📈 Intelligent feedback | Higher, lower and correct indicators appear in guess history. |
| 📊 Live statistics | Track both players' attempts and guess histories. |
| 🛑 Duplicate guess validation | Prevents repeated guesses in the normal interface. |
| 🏆 Match results | Win/loss overlay displays final attempt counts. |
| 📡 Connection monitoring | Displays Firebase connection status. |
| 📱 Responsive interface | Mobile-friendly layout, gradients and CSS animations. |
| ⌨️ Keyboard support | Submit room forms and guesses with Enter. |

## 🛠 Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Structure | HTML5 | Game screens and controls |
| Styling | CSS3 | Responsive layouts and animations |
| Game engine | Vanilla JavaScript | Validation, turns, comparison and UI updates |
| Cloud data | Firebase Realtime Database | Room state and synchronization |
| SDK | Firebase Web SDK 8.10.1 | Database access and listeners |
| Hosting | GitHub Pages | Static web deployment |

## 🏗 Architecture

```mermaid
flowchart LR
    A[Player 1 Browser] <-->|Read / Write / Listen| F[(Firebase Realtime Database)]
    B[Player 2 Browser] <-->|Read / Write / Listen| F
    G[GitHub Pages] -->|HTML CSS JS| A
    G -->|HTML CSS JS| B
```

Both browsers run the game logic locally. Firebase acts as the shared state layer, broadcasting room changes through realtime value listeners.

<details>
<summary><b>🔄 Explore the game lifecycle</b></summary>

```mermaid
flowchart TD
    A[Open PickRight] --> B{Create or join?}
    B -->|Create| C[Generate room code]
    C --> D[Wait for opponent]
    B -->|Join| E[Enter room code]
    E --> F{Room available?}
    F -->|No| E
    F -->|Yes| G[Start match]
    D --> G
    G --> H[Current player submits guess]
    H --> I{Correct?}
    I -->|No| J[Save higher or lower feedback]
    J --> K[Switch turn]
    K --> H
    I -->|Yes| L[Record winner]
    L --> M[Display match results]
```

</details>

<details>
<summary><b>🗃️ Explore the Firebase data model</b></summary>

```text
rooms/
└── ROOM_CODE/
    ├── roomCode
    ├── createdAt
    ├── player1/
    │   ├── name
    │   ├── secretNumber
    │   ├── attempts
    │   ├── guesses/
    │   └── connected
    ├── player2/       (same structure)
    ├── gameActive
    ├── currentTurn
    ├── gameStatus
    └── winner         (after a correct guess)
```

Each guess record contains a number, comparison result and server timestamp. Firebase stores pushed guess records under generated keys.

</details>

## 🚀 Local Setup

### 1. Clone the repository

```bash
git clone https://github.com/shivamkumar9935/pickright.git
cd pickright
```

### 2. Configure Firebase for your own deployment

1. Create a project in the [Firebase Console](https://console.firebase.google.com/).
2. Register a web application and enable Realtime Database.
3. Replace the `firebaseConfig` object in the game's HTML with your own web configuration.
4. Configure appropriate database access rules. Do not expose unrestricted public read/write access. The current client-only design needs authentication and authorization changes before it can enforce secure multiplayer access.

### 3. Launch the game

From the folder containing the game's HTML, run:

```bash
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) and select the game HTML file if it is not loaded automatically. Alternatively, use VS Code Live Server.

### 4. Test multiplayer

Open the game in two browser windows, create a room in one and join it in the other. Test turn switching, duplicate guesses, attempt counts and match completion.

An internet connection is required for the Firebase SDK and database.

## 🧩 Implementation Highlights

<details>
<summary><b>View the main JavaScript functions</b></summary>

| Function | Responsibility |
|---|---|
| `initializeFirebase()` | Initialize Firebase and monitor connectivity |
| `generateRoomCode()` | Generate a four-character room code |
| `createRoom()` | Write a new room to the database |
| `joinRoom()` | Check room availability and add a challenger |
| `startGame()` | Initialize the match and attach room listeners |
| `makeGuess()` | Validate, compare and record a guess; switch turns |
| `updateUIFromRoom()` | Synchronize turn controls, attempts and histories |
| `checkForWin()` | Detect a finished match |
| `showWinOverlay()` | Display the result and attempt counts |
| `exitGame()` | Mark the player disconnected and detach listeners |

</details>

## 🗺 Roadmap

- [x] Create and join multiplayer rooms
- [x] Realtime state synchronization
- [x] Turn-based guessing and feedback
- [x] Guess history and attempt tracking
- [x] Win/loss result screen
- [ ] Consistent number-range labels and configurable difficulty
- [ ] Secure server-side guess verification and Firebase Authentication
- [ ] Atomic room joining and turn updates
- [ ] Room-code collision checks and automatic room cleanup
- [ ] Reconnection and opponent-disconnect handling
- [ ] Rematch functionality
- [ ] Match timer and leaderboard

<details>
<summary><b>⚠️ Current limitations and security notes</b></summary>

PickRight is a learning-project prototype. Secret numbers are stored in shared room data and compared in client-side JavaScript; they are not protected against a player inspecting the database or browser developer tools. Debug logs also contain game data. A production version should move secret comparison to trusted server-side logic, remove sensitive game logs, use authenticated access and enforce atomic turn changes. The supplied code does not establish what database security rules are deployed.

</details>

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
