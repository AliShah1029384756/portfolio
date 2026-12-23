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
