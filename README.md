# Multiplayer Rock-Paper-Scissors (Java)

A real-time, networked multiplayer Rock-Paper-Scissors game with a graphical user interface.  
Built as part of **NJIT IT114 coursework**, this project demonstrates client-server communication, GUI design with Swing, and multiplayer game logic.

---

## Features
- **Client-Server Architecture**: Multiple players connect to a central server over sockets.  
- **Game Modes**: Classic RPS and extended RPS-5 (Rock, Paper, Scissors, Lizard, Spock).  
- **Interactive GUI** (Java Swing):  
  - **Connection UI** – Connect to the server with username/host/port.  
  - **Ready Check UI** – Toggle readiness, view connected users, and select game settings.  
  - **Game Area UI** – Make picks, track scores, and see live game events.  
- **Player Status Tracking**: Ready, pending picks, eliminated.  
- **Spectator Mode**: Join as a non-player to watch ongoing games.  
- **Away Mode**: Temporarily skip rounds.  
- **Post-Game Flow**: Automatic countdown for rematches and return to lobby.  

---

## Tech Stack
- **Language**: Java  
- **GUI**: Java Swing  
- **Networking**: Socket-based client-server model  
- **Concurrency**: Multithreading for handling multiple players and rooms  

---

## Setup / Installation

Clone the repository:
```bash
git clone https://github.com/mramos822/rps-multiplayer-java.git
cd rps-multiplayer-java
```

Compile the project:
```bash
javac Project/**/*.java
```

Run the server:
```bash
java Project.Server.ServerMain
```

Run a client (in another terminal or machine):
```bash
java Project.Client.ClientMain
```

---

## Contributions
This project was designed and implemented by myself as part of NJIT coursework.

**My contributions included:**
- Full design and implementation of client-side GUIs (Connection UI, Ready Check UI, Game Area UI).
- Built server-side game logic for Classic RPS and RPS-5, including elimination rules and tie handling.
- Developed Ready Check system with real-time player readiness tracking.
- Added Spectator Mode to allow non-players to watch games live.
- Implemented Away Mode, letting users skip rounds without disconnecting.
- Integrated post-game countdown system and automatic lobby return.
- Wrote and debugged networking logic with Java Sockets and multithreading to handle multiple players simultaneously

---

## Future Improvements
- Add persistent score tracking across multiple sessions.
- Implement in-game chat for lobby and active rooms.
- Deploy a hosted online server for external play.
- Enhance UI visuals with improved styling and animations.
- Expand game modes with new mechanics and scoring systems.

