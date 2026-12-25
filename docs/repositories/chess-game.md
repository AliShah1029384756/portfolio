# Chess Game (Multiplayer)

## Role

Networking-focused coursework project demonstrating real-time multiplayer interaction through a browser-based chess game.

## Purpose

Implement a playable two-player chess system where users can connect, synchronize moves, and complete a valid game session.

## Technical Highlights

- Real-time move synchronization
- Socket.IO/WebSocket communication
- Chess.js rule validation
- Event-driven server communication
- Browser-based game interface

## Technology

- Node.js
- Socket.IO
- Chess.js
- HTML/CSS/JavaScript

## Architecture

```text
Browser Player A ─┐
                  ├── Socket.IO ── Node.js Server
Browser Player B ─┘                    │
                                      ↓
                              Move/session events
                                      ↓
                              Chess rule validation
```

## Limitations

The project is primarily coursework/local-execution focused. Production-style matchmaking, persistent game history, reconnect/session recovery, and stronger room management are future improvements.

## Relationship to Other Projects

It is another networking/realtime example alongside `p2p-communication-system`, but the engineering problem is different:

- Chess → synchronized real-time multiplayer game state
- P2P Communication → peer-to-peer communication/file sharing

## Portfolio relevance (qualitative context only — not a formal score)

Useful as supporting coursework evidence; this is not a formal ranking. Useful for demonstrating WebSockets, event-driven systems, real-time synchronization, and integration of a domain rules engine.

## Documentation Decision

The original README already described the problem, solution, features, stack, setup, limitations, and roadmap clearly. No unnecessary code changes were justified. This archive entry preserves the project's role for future profile selection.

## Status

**DOCUMENTED / FROZEN**


## Taxonomy and duplicate-resolution notes

- **Primary category:** University & Coursework.
- **Secondary tags:** Real-time systems, multiplayer game, Socket.IO, Node.js, chess rules engine.
- **Standalone repository:** https://github.com/AliShah1029384756/chess-game
- **Academic archive folder:** https://github.com/AliShah1029384756/university-course-projects/tree/main/Chess%20Game
- **Browser preview:** https://alishah1029384756.github.io/AliShah1029384756/demos/university-chess-game/ — standalone sample-data preview, not connected to the original backend.
- **Duplicate resolution:** The standalone repository and the archive's `Chess Game/` folder share matching Git blob SHAs for the README, server.js, package.json, package-lock.json and public directory. Treat them as two storage locations for one canonical project, not two separate projects.
- **Related but distinct implementation:** `Computer Networks/CN_proj/` inside the same archive has a separate `app.js`, package manifest and expanded room/spectator/chat implementation. It has its own record: [Computer Networks — Real-Time Multiplayer Chess](computer-networks-multiplayer-chess.md). Do not merge its features or code into this record.
- **Formal ranking:** Not assigned under the central framework; earlier qualitative portfolio positioning is not a verified score.
- **Remaining checks:** Build and test the original server, confirm academic attribution, review room/session security and compare behavior with the newer CN_proj implementation.
## Source review update — 25 December 2026

Reviewed current `server.js`, `public/js/script.js`, README and package manifest. Static review only; no live Socket.IO session or browser exploit test was performed.

### Additional verified findings
- **Chat HTML injection / XSS risk:** the server relays the client-supplied `message` and `username` without validation or encoding. The browser renders both through `innerHTML` in the chat message element. Untrusted chat content can therefore be interpreted as HTML/script by other clients.
- **Unauthorised game termination events:** `acceptDraw` broadcasts an accepted draw and ends the game without checking that the sender is a player or that an opponent draw offer exists. `timeOut` similarly accepts a client-supplied color and ends the game without checking player role or server-measured time.
- **Client-controlled chat identity:** the chat event accepts the username supplied by the sender instead of consistently using the username stored on the socket/session.
- **State is process-local:** rooms, board state and timers are held in an in-memory object; no persistent game history or multi-instance shared state is present in the inspected implementation.

The server does enforce turn ownership for chess moves through the socket's assigned player role and validates moves through Chess.js. That positive control does not cover the separate draw, timeout or chat handlers above.

### Assessment
Keep this as a coursework real-time networking demonstration, not a hardened public multiplayer service. Prioritize safe text rendering, server-derived identity, player/offer checks and server-authoritative clocks before public deployment. No source files were changed and no tests were executed.
