# Computer Networks — Real-Time Multiplayer Chess

> **Record status:** Nested README, package manifest and source organization inspected; end-to-end multiplayer runtime remains unverified.  
> **Primary category:** University & Coursework  
> **Source folder:** https://github.com/AliShah1029384756/university-course-projects/tree/main/Computer%20Networks  
> **Browser adaptation:** https://alishah1029384756.github.io/AliShah1029384756/demos/university-computer-networks/  
> **Case study:** https://alishah1029384756.github.io/AliShah1029384756/projects/university-computer-networks.html

## Identity and attribution

- **Deliverable:** Real-time two-player multiplayer chess application submitted within Computer Networks coursework.
- **Individual/team contribution:** **Unknown — verify**. Treat as academic coursework until original team/role evidence is confirmed.
- **Relationship to Chess Game:** This is distinct from the separate `Chess Game` folder and the existing standalone chess record. This project is the networked multiplayer coursework application.

## Product summary

A browser-based multiplayer chess application using a server-authoritative game state, room membership and real-time communication. It supports two player seats and additional spectators.

## Verified source scope

The nested project README identifies:
- Create a named room or join an existing room.
- First two participants are assigned White and Black; additional participants are spectators.
- Server-side chess.js validates moves and broadcasts authoritative FEN state.
- Spectators can request an open seat after a player leaves.
- Room chat is broadcast to room members.
- Express and Socket.IO server, EJS views and browser client.
- Health endpoint and Node built-in test runner.
- Validation for room names, usernames and chat messages, membership checks, rate limiting and safe text rendering, as documented by the source review notes.

## Technology

- Node.js 18+.
- Express 4.
- Socket.IO 4.
- EJS.
- chess.js server dependency.
- Browser chess.js client script loaded from a CDN.
- Node built-in test runner.

## Browser preview boundary

The portfolio preview simulates rooms, players, moves and chat locally. It does not create real Socket.IO connections or synchronize games between devices.

## Security and runtime boundaries

- No user account system or private room invitation is described.
- Room names are identifiers, not passwords.
- Room state is held in server memory and disappears on process restart.
- Socket connections are not authenticated.
- The README says full browser-to-browser gameplay and HTTPS deployment were not performed during source review.
- This is academic coursework, not a production multiplayer service.

## Remaining verification

1. Run the documented build and test commands.
2. Test two players and spectators across separate browsers/devices.
3. Verify reconnect, leave/disconnect, seat promotion and room cleanup.
4. Review authorization, abuse limits and chat privacy.
5. Confirm course team and the user's individual contribution.

## Ranking

**Overall score:** Not assigned.  
**Confidence:** Medium for architecture and documented safeguards; low-to-medium for actual deployed runtime until end-to-end testing.

## Change log

- 2026-12-23 — Initial record created after inspecting the nested README, package manifest and root coursework README.


## Direct source audit — 25 December 2026

Inspected `app.js`, browser `script.js`, `lib/validation.js`, `package.json` and both Node test files.

- Server-side architecture is present: Express serves EJS/static assets, Socket.IO manages rooms, and server-side `chess.js` validates player moves and broadcasts FEN state. Role/turn checks prevent spectators and the wrong player from moving.
- Room names are validated and stored in a null-prototype object; room count and spectator count have caps. Usernames and chat messages are normalized and length-limited. Chat identity is taken from the server socket session, not the client-supplied username.
- Membership is checked before move/chat/seat-promotion actions. The test suite includes validation cases and a Socket.IO integration scenario for room creation/joining, outsider chat rejection, server-derived chat identity and spectator promotion.
- Browser client still loads chess.js and Tailwind from CDNs; offline operation is not established. The browser script uses drag-and-drop for piece movement; touch/mobile interaction and accessibility are not established by the inspected source.
- Server state is held in memory, there is no authentication/account system or private invitation mechanism, and the chat is not end-to-end encrypted. The README appropriately classifies this as coursework, not production service.
- The integration test opens a local server and exercises a representative room/chat/promotion flow, but source presence alone does not prove it passes. No npm install, build, test command, real browser play, multi-device test, deployment/HTTPS check or dependency/security audit was executed in this documentation pass.
- Individual contribution remains unverified; do not attribute the entire team deliverable to the user without evidence.

**Assessment:** A more complete networked coursework project than the portfolio's local browser simulation: real Socket.IO server architecture and meaningful server-side validation are present in source. Keep the preview-versus-real-server distinction explicit.
