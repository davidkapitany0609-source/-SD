# Project memory

## Product intent & audience

- Interactive "bunker" game/simulation in a single HTML file: bunker setting with rooms, a "szoba" (room) containing a desk with a tablet.
- Tablet displays an "ÜSD" file (document with sections); specific passage titled "Fekete szüret, fekete hajnal" must be shown/linked there.
- Players have a profile (name + profile picture); profile setup must be persistently visible inside the bunker and within the room.
- Hungarian-speaking user; all UI text in Hungarian.

## Brand personality & voice

- Narrative, atmospheric tone ("Fekete szüret, fekete hajnal" — dark/thematic content suggests dramatic storytelling).
- Voice should match game fiction rather than generic UI copy.

## Visual design & UX direction

- Persistent HUD element for name + profile picture, visible in bunker and room views.
- Tablet as an interactive in-scene object; tablet should open the ÜSD file directly at the "Fekete szüret, fekete hajnal" section.
- "Látványos" (spectacular) vote/poll feature requested inside that passage — visually striking voting UI (buttons, progress/results display).

## Decisions, constraints & rationale

- `index.html` was found empty (2 bytes); original bunker game content missing from the project. User was asked to restore a prior version via Version History before changes proceed.
- If no restorable version exists, fallback plan: rebuild the game from scratch including the three requested features (persistent profile display, tablet → ÜSD → "Fekete szüret, fekete hajnal" section with spectacular poll, downloadable HTML).
- Deliverable at the end: a downloadable single-file HTML version of the game.

## Open questions & assumptions

- Assumption: user can restore the lost `index.html` via Version History; pending confirmation ("kész" reply expected).
- Unresolved: original game structure (rooms, tablet mechanics, ÜSD content) unknown until file is restored — rebuild scope unclear if restore fails.
- Details of the poll design (voting options, participants, result logic) not yet specified by user.