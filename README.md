# Breakout — JavaFX Game with a Live Spectator Client

> A brick-breaker game written in **JavaFX**. While you play, the game broadcasts its state over **UDP multicast**, so a second application can watch the match live. The project also records sessions to **XML**, replays them and generates its own class documentation through **reflection**.

![Java](https://img.shields.io/badge/Java-8-ED8B00?logo=openjdk&logoColor=white)
![JavaFX](https://img.shields.io/badge/JavaFX-FXML-4B8BBE)
![Networking](https://img.shields.io/badge/Networking-UDP%20multicast-0A7EA4)
![Concurrency](https://img.shields.io/badge/Concurrency-threads%20%7C%20tasks-6DB33F)
![NetBeans](https://img.shields.io/badge/NetBeans-Ant%20project-1B6AC6?logo=apachenetbeanside&logoColor=white)

## Table of contents

- [Overview](#overview)
- [Gameplay](#gameplay)
- [Techniques demonstrated](#techniques-demonstrated)
- [Live spectator mode](#live-spectator-mode)
- [Recording, replay and documentation](#recording-replay-and-documentation)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Project status and limitations](#project-status-and-limitations)

## Overview

The repository contains two JavaFX applications:

| Application | Folder | Role |
|---|---|---|
| **BreakoutGame** | repository root | The playable game. It also sends the current game state to the network. |
| **BreakoutGameClient** | `BreakoutGameClient/` | A read-only spectator window that receives the game state and mirrors the match. |

Beyond the game itself, the project is a showcase of core Java techniques: multithreading, JavaFX concurrency, network programming, object serialization, XML processing and reflection.

## Gameplay

- The game opens in a 600 × 400 window titled *Breakout Ball*. Press **PLAY!** to start.
- **Controls:** move the mouse — the paddle follows the horizontal position of the pointer.
- The wall consists of **15 bricks** in random colours (three rows of five).
- Every brick is worth **10 points**.
- The round is lost when the ball reaches the bottom of the window (*"Game over! Your score is: …"*) and won when all bricks are cleared (*"You won the game! Your score is: …"*). The button then offers **Retry!** or **Play Again!**.

| Button | Action |
|---|---|
| **PLAY!** | Start a round |
| **S** | Save the recording of the session to `breakout.xml` |
| **Load** | Replay a recording from `breakout.xml` |
| **Print** | Generate the class documentation `dokumentacija.html` |

## Techniques demonstrated

| Area | Implementation | Where |
|---|---|---|
| **Game loop** | A JavaFX `Timeline` that ticks every 10 ms and handles collisions with the walls, the paddle and the bricks | `src/controllers/mainController.java` |
| **Multithreading** | Dedicated threads move the ball and the paddle and hand their UI updates to the JavaFX application thread with `Platform.runLater` | `src/threads/` |
| **JavaFX concurrency** | A `Task` tracks brick hits in the background and publishes the score through property binding | `src/tasks/ScoreTask.java` |
| **Networking** | The game state is sent as UDP datagrams to a multicast group; the client joins the group with a `MulticastSocket` | `src/multicast/ServerThread.java`, `BreakoutGameClient/src/multicast/ClientThread.java` |
| **Serialization** | A `Serializable` snapshot class carries brick count, score, paddle position and ball position | `src/data/Gamedata.java` |
| **XML (DOM)** | Session recordings are written with the DOM API and a `Transformer`, and parsed again for replay | `src/controllers/mainController.java` |
| **Reflection** | Classes, superclasses, interfaces, fields, constructors and methods of the project are inspected at run time and written to an HTML page | `src/utils/ReflectionUtils.java` |
| **Synchronization** | A producer / consumer brick generator built on a `BlockingQueue` and a `ScheduledExecutorService` (included as a demonstration; the game itself builds its wall directly) | `src/synchronization/` |

## Live spectator mode

```mermaid
flowchart LR
    G["BreakoutGame<br/>playable game"]
    M(("UDP multicast group<br/>230.0.0.1, port 4446"))
    C["BreakoutGameClient<br/>spectator window"]

    G -->|"serialized game state"| M
    M --> C
```

On every tick of the game loop the current state is queued for the sender thread, which transmits it to the multicast group configured in `socket.properties`:

```properties
CLIENT_PORT=4446
GROUP=230.0.0.1
```

Each update consists of two datagrams:

1. the **length** of the payload,
2. the **payload** — a serialized `Gamedata` object with the number of bricks left, the score, the paddle position and the ball position.

The client joins the group, reads both datagrams, deserializes the object and updates its own window on the JavaFX application thread. Because multicast needs no connection, the client can be started before or after the game.

## Recording, replay and documentation

- **Recording** — while a round is running, every state snapshot is kept in memory. The **S** button writes them to `breakout.xml`: a `<Gamedata>` root element with one `<data>` entry per tick, holding `<bricknumber>`, `<score>`, `<paddlexposition>`, `<circlexposition>` and `<circleyposition>`. The repository includes a sample recording.
- **Replay** — the **Load** button parses the file with the DOM API and feeds the recorded positions back into the scene.
- **Documentation** — the **Print** button walks through the `src/` folder, loads every class by name and writes a summary of its structure to `dokumentacija.html`. The generated page and the dialog texts are in Croatian.

## Project structure

```text
.
├── socket.properties                  # multicast group and port
├── breakout.xml                       # sample session recording
├── src/
│   ├── game/                          # BreakoutGame (application class) and main.fxml
│   ├── controllers/mainController.java# game logic, recording, replay, documentation
│   ├── data/Gamedata.java             # serializable state snapshot
│   ├── multicast/ServerThread.java    # UDP multicast sender
│   ├── threads/                       # ball and paddle threads
│   ├── tasks/ScoreTask.java           # JavaFX background task
│   ├── synchronization/               # producer / consumer brick generator
│   └── utils/                         # byte, file, reflection and thread helpers
└── BreakoutGameClient/                # second NetBeans project: the spectator client
    ├── socket.properties
    └── src/
        ├── breakoutgameclient/        # application class and game.fxml
        ├── controllers/gameController.java
        ├── multicast/ClientThread.java# UDP multicast receiver
        └── data/, utils/
```

## Getting started

### Prerequisites

- JDK 8 with JavaFX included (for example Oracle JDK 8); on newer JDKs JavaFX has to be added separately
- NetBeans — both folders are NetBeans Ant projects (created with NetBeans 8.2)
- A network interface that supports multicast; running both applications on the same machine works out of the box

### Run

```bash
git clone https://github.com/MatejKatic/JavaGame.git
```

1. Open the repository root (project **BreakoutGame**) and the `BreakoutGameClient` folder as two projects in NetBeans.
2. Run **BreakoutGameClient** (main class `breakoutgameclient.BreakoutGameClient`) to open the spectator window.
3. Run **BreakoutGame** (main class `game.BreakoutGame`) and press **PLAY!**. The spectator window starts mirroring the game.

Each application reads `socket.properties` from its own project folder, so start them from their project directories (NetBeans does this by default). The **Load** and **Print** buttons likewise expect `breakout.xml` and the `src/` folder in the working directory.

## Project status and limitations

This is a study project, kept here as a portfolio piece:

- The game has a single level and a single life.
- The replay feature is experimental and does not yet reproduce a recording smoothly.
- The spectator client rebuilds the brick wall from the number of bricks left rather than from their exact positions, so its wall can differ from the one in the game.
- Datagrams are sent without acknowledgement or ordering, as usual for UDP.
- There are no automated tests.

---

Maintained by [MatejKatic](https://github.com/MatejKatic)
