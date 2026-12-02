# Jeopardy X Quizduell

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![WebRTC](https://img.shields.io/badge/WebRTC-333333?style=flat-square&logo=webrtc&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

Jeopardy style quiz show with buzzers and live webcams, built with React and Python.

> [!NOTE]
> Finished side project from 2026, in a playable version. Built for game nights in a local network.

---

## About

A quiz show in the style of Jeopardy for a group of friends in the same network. A moderator opens questions from a board, players buzz in from their own devices and see each other through their webcams. I built it to learn real time communication with Socket.IO and peer to peer video with WebRTC.

---

## Features

- Question board with categories and point values, loaded from a JSON file
- Text, image and mixed questions with extra image hints
- Buzzer for every player, controlled by the moderator
- Live webcam streams between all players (peer to peer)
- Scoring: correct answers add points, wrong answers subtract half
- Sound effects and a winner screen

---

## Tech

TypeScript · React 19 · Vite · Python · python-socketio (aiohttp) · PeerJS (WebRTC) · Docker Compose

---

## Getting Started

### Run with Docker

```bash
docker compose up --build
```

→ Frontend: `http://<server-ip>:5173`
→ Backend: `http://<server-ip>:5000`

### Run manually

```bash
# backend
cd backend
pip install -r requirements.txt
python server.py

# frontend (from the project root)
npm install
npm run dev -- --host   # --host makes it reachable for other devices
```

### Allow the camera over HTTP

Browsers only allow camera access on secure origins. In a local network without HTTPS you have to add an exception for `http://<server-ip>:5173`.

**Firefox:** open `about:config`, set `media.getusermedia.insecure.enabled` and `media.devices.insecure.enabled` to `true`, add the URL to `dom.securecontext.whitelist` and restart Firefox.

**Chrome, Edge, Brave:** open `chrome://flags/#unsafely-treat-insecure-origin-as-secure`, enable it, enter the URL and relaunch.

---

## Board Format

Questions live in a JSON file in `backend/questions/`. Every question needs a `type`:

| Type | Content | Required fields |
|---|---|---|
| `text` | Text only | `id`, `value`, `type`, `text`, `answer` |
| `image` | One image with text | `id`, `value`, `type`, `text`, `image_main`, `answer` |
| `mix` | Main image plus hint images | `id`, `value`, `type`, `text`, `image_main`, `hints`, `answer` |

```json
{
  "board_name": "The Ultimate Quiz Duel",
  "categories": [
    {
      "name": "Image Gallery",
      "questions": [
        { "id": "q1", "value": 100, "type": "text", "text": "What is the capital of France?", "answer": "Paris" },
        { "id": "q2", "value": 200, "type": "image", "text": "Identify this object:", "image_main": "/images/example/imageA.png", "answer": "Microscope" }
      ]
    }
  ]
}
```

---

## Moderator Controls

| Action | Effect |
|---|---|
| Open Question | Disables all buzzers and shows the question |
| Release Buzzer | Enables the buzzers |
| Correct (+) | Adds the points, closes the question and passes the turn |
| Incorrect (−) | Subtracts half the value and re enables the other buzzers |
| No Answer | Closes the question without points |

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Camera access denied | Check `window.isSecureContext` in the browser console. If it is `false`, the exception above is missing. |
| Other players' video not visible | Check that the backend is running and no firewall blocks peer to peer connections. |
| Mixed content errors | Keep HTTPS disabled in the Vite config, the backend runs on plain HTTP. |

---

## Status

| Area | State | Note |
|---|---|---|
| Game flow, buzzer, scoring | ✓ Done | |
| Webcam streams | ✓ Done | Local network only |
| HTTPS setup | ✗ Not done | Camera needs a browser exception |
| Development | ✓ Finished | Playable version, no new features planned |

---

## Screenshots

![Question board with three players on webcam](docs/screenshots/board.png)

**A round from a player's view:** the question stays blurred until the moderator releases the buzzers, then the first player to buzz answers.

![A player buzzes in and answers a question](docs/screenshots/gameplay-player.gif)

**The same round from the moderator's view:** the moderator sees the answer, marks a wrong answer (the other players can buzz again) and then a correct one.

![The moderator judges a wrong and a correct answer](docs/screenshots/gameplay-moderator.gif)

| Join screen | Question with buzzer |
|---|---|
| ![Join screen with name field and role choice](docs/screenshots/join.png) | ![Question overlay with the buzzer button](docs/screenshots/question.png) |
| **Final round: the last five questions count double** | **Winner screen** |
| ![Board in the final round with x2 badges](docs/screenshots/final-round.png) | ![Winner screen with final scores](docs/screenshots/winner.png) |

<sub>Recorded with the example board from `backend/questions/example_1.json`. The webcams are simulated with generated test videos.</sub>

---

## Credits

<!-- Quelle der Sounds in public/sounds eintragen. Falls unbekannt, die Zeile unten stehen lassen. -->
Sound effects in `public/sounds/` are not covered by the MIT license.

---

## License

[MIT](LICENSE) © 2026 MrXMrQ
