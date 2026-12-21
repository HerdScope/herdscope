# HerdScope changelog

<!-- Gerado por tools/release/news.mjs a partir de docs/novidades. Não editar. -->

## 1.0.4 — 2026-12-21

### New

- **HS3:** in the herd notebook, with "Not found" on, an animal you shot but have not harvested yet leaves the members and shows in "No longer in the save" as "Shot, not harvested yet". After the harvest it moves to the harvested list. The save marks the shot animal even when you cannot confirm the kill in the game.

## 1.0.3 — 2026-12-21

### Fixed

- **HS3:** the map data (points and zones) now comes from the current game version, and the "some zones may have changed" notice no longer shows. The zones did not change in the game update.

## 1.0.2 — 2026-12-21

### New

- **General:** in the herd notebook, with "Not found" on, the "No longer in the save" list also shows animals without notes that left the herd with no harvest recorded (up to 10, most recent first), with the reason and when. In Way of the Hunter 2, an animal you shot but have not harvested yet stays in this list until you harvest it, then moves to the harvested list.

### Improved

- **General:** the herd notebook lists (members, no longer in the save, and harvested) collapse with a click on the title, and the choice is kept.
- **General:** in the notebook, the list of animals no longer in the save sits between the members and the harvested.

### Fixed

- **WOTH2:** the weather forecast shows when the weather changes in hours and minutes and at the game time (for example, "+1 h 17 · 09:58"). The hour used to be rounded, so the change seemed to come earlier or later than the game shows.

## 1.0.1 — 2026-12-20

### New

- **General:** Support the project screen, with donations by Pix or PayPal. The app stays complete for everyone; donors get a supporter code by email, which shows a badge in the app and can put their name in the credits.

### Improved

- **General:** the manual explains that clicking an animal on the Herds screen takes you straight to the herd's position on the map.
- **General:** the bottom of the Home screen no longer shows an app "edition", which does not exist: there is a single HerdScope, complete for everyone.

## 1.0.0 — 2026-12-20

First public version of HerdScope, for Way of the Hunter 2 and Hunting Simulator 3.

### New

- **General:** automatic reading of both games' saves, without ever changing them, with a history that stays on your computer.
- **General:** every screen, date and number in English or Portuguese, following the Windows language.
- **General:** updates from inside the app, in Settings, showing what is new before you install.
- **General:** three user levels, from Novice, where the app shows everything, to Ranger, where you discover and take notes.
- **General:** dashboard with the population of each species, your kills, your records and where you lose hunting points.
- **General:** map with herds, need zones, points of interest, kills and your own points.
- **General:** herds screen, with every herd in the save in one list with filters.
- **General:** history of what changed between saves, and a kill log you can export to Excel.
- **WOTH2:** a notebook for each herd, with star estimates, tags, notes and a warning for the last year of life.
- **WOTH2:** import of notes exported from Toybox.
- **HS3:** daily schedule of each species, worked out from sunrise and sunset on the map.
- **HS3:** the medal of each harvested animal and how far it was from the next one.
