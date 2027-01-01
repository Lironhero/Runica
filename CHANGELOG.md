# Runica changelog

## 1.1.23 (01/01/2027 20:46)

Fixes and previews for construction mode.

- Fixed: floors, floor switching, wall modes, show roof and walls had no effect on screen (the game draws with
  WebGPU and construction mode was only connected to the other renderer).
- Fixed: dragging to build walls or floors did nothing; the wall projection and cost show while dragging again.
- Fixed: why a build cannot be confirmed (missing materials, a room without a door) now shows at the top of the screen.
- With a tool and nothing chosen there is no square: whatever is under the mouse glows.
- Moving and placing show a see-through preview; hold the left button and drag to turn the item before letting go.
- Floors show a see-through preview; laid floor removes the dirt and other details on the tile.
- All the game's floors, terrains and window walls are in the catalog.
- "Hide near walls" and "Hide all walls" also hide the floors above and the roof.
- The side panels and inventory work while building (actions that change the world are held until you leave).
- Properties have their own fourth tab in the quest panel, beside the three original ones, and the list uses the
  whole panel.
- Stairs going down open the floor under them; removing them brings it back.
- Fixed: being moved out of a closed room upstairs could leave you in the air outside the building.
- Ladders join floors in pairs: one going up needs a floor above and brings the one going down; a ladder in the
  middle of three floors goes both ways.
- A roof is not a floor to climb to, and a ladder going both ways shows the one up and the one down together.
- The arrows tilt the camera while building, also after clicking the build panel.
- A construction screen the server no longer knows about closes instead of ignoring its buttons.
- A door or window is aimed at an existing wall, takes its place and faces the same way.
- Ctrl and drag takes laid floor up again; Z and X turn the item being placed; the arrows tilt and turn the camera.
- The fourth quest tab looks and marks itself like the other three.
- Changes show sooner: a preview stays until the game has redrawn, and only what changed is rebuilt.

## 1.1.20 (30/12/2026 19:05)

- Settings: the Areas page now opens inside the Settings window, like the other pages, and scrolls.
- Adventurers train Agility: laps on the Gnome Stronghold course and on the Draynor, Al Kharid, Varrock, Canifis,
  Falador, Seers', Pollnivneach, Rellekka and Ardougne rooftops (tried on a test server, not yet in game).
- The area influence button by the minimap highlights in dim white, like the orbs around it.
- Pointing at it (or at any Areas window) no longer leaves the text of the button underneath on screen.

## 1.1.19 (30/12/2026 18:10)

- Runica now opens with a small window: the installed version and what changed in it, Play, Update when a newer
  version is published, and going back to the version before. Your saves are copied before changing versions.
- Updates come from the project's page on GitHub, which holds only the game and these notes, never the source.
- New program, Gerenciador Runica: builds and kept versions, project backups, GitHub sign-in and page, choosing
  which build is published, going back, and required updates. Nothing is sent to GitHub unless you ask.
- Notice boards face the open side, with their backs to walls where there is one.
- Settings: the Areas button can be clicked again.
