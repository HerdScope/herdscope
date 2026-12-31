# HerdScope changelog

<!-- Gerado por tools/release/news.mjs a partir de docs/novidades. Não editar. -->

## 1.0.17 — 2026-12-31

### New

- **General:** you can have more than one save in the same game folder, such as your main one and a test one. Each has its own history, notes, name, level and spoiler mode.
- **General:** you can swap one save for another from the app, in Settings, with the game closed and Steam Cloud turned off for it. The save in use is copied first. You can also bring in a save from somewhere else: `.nrgs` for WOTH2, `.sav` for HS3 or a `.zip` with the save inside.
- **General:** a stored save can be removed from the app with the trash button in Settings. The game file is not changed.
- **WOTH2:** when importing Toybox notes, you choose which save receives them.

### Improved

- **General:** the save and map you choose apply to every screen until you choose another, even after closing the app.
- **WOTH2:** challenges now count the total of all stages, as on the game's screen. Before, the count covered only the current stage.
- **General:** the app's database changes in this version. After updating, you cannot go back to 1.0.16 with the same history.

### Fixed

- **General:** in a small window, the map could cover the calendar and the weather forecast.

## 1.0.16 — 2026-12-30

### New

- **General:** the Missions screen, in the menu, brings together the WOTH2 missions and challenges and the HS3 contracts, split into All, Pending and Completed, with objectives, progress and reward.
- **General:** from the mission straight to the map: when an objective asks for an animal with certain traits, a button highlights on the map the herds that have one like it. Without spoiler mode, only the ones you have already found are included; at the Ranger level, the option is not shown.
- **WOTH2:** the Missions screen shows your rank, level, the XP you still need, your money and what the next level unlocks.
- **HS3:** the Missions screen shows your money, Field Points and reputation with each character. Daily contracts go from the easiest to the hardest.

## 1.0.15 — 2026-12-29

### New

- **General:** on the map, you now show up as the same arrow the game uses, pointing where you were looking the last time the game saved.
- **General:** the "Points of interest" option, under Show, hides the game's places from the map, such as cabins, camps, hunting stands and towers.
- **WOTH2:** each habitat's name now comes with its type, public or private, on the map and on the other screens.

### Improved

- **General:** the icon of the selected herd is larger than the others on the map, with a gold outline.

### Fixed

- **WOTH2:** with two identical animals in the same herd, the notebook could mix up the one you had already harvested with the one still waiting to be harvested.
- **WOTH2:** the state of a species in a region now follows the same rule as the game. Some were shown as Healthy in regions where they can only reach Stable, and others as Stable when they were already Vulnerable. The estimated herd size for each state was corrected too.

## 1.0.14 — 2026-12-28

### Improved

- **General:** when you open a herd's panel, the map centers on that herd without changing the zoom.
- **General:** in the herd panel, the list of animals no longer in the save is now three: "Shot, not harvested yet", "Died in the last year of life" and "No harvest recorded". They only show with "Not found" on.
- **General:** the map remembers its filters when you switch screens or close the app. When you reach it from another screen, such as Herds, it opens with the default filters, so nothing stays hidden.
- **General:** the sex and zone filters are gone from the map. The Zones option, under Show, is still there.
- **HS3:** in the herd panel, the animals without a herd that use the same zones now come right after the members.

### Fixed

- **HS3:** an animal you had just shot could show up among the members, as hit and still alive. It now goes straight to "Shot, not harvested yet".

## 1.0.12 — 2026-12-28

### New

- **General:** the menu on the left now has icons and can be collapsed to leave more room. The app remembers your choice.
- **WOTH2:** the herd panel shows the estimated herd size with the current state of the species in the region, and the range for each state possible there.
- **WOTH2:** in the herd notebook, a red drop marks a mortally wounded animal that is still alive. It only shows with "Not found" on.
- **HS3:** the panel shows how many animals were in each type of zone in the last save, and the zone in use has a stronger fill on the map. It only shows with "Not found" on.
- **HS3:** the herd panel also lists the animals that live outside the herd and use the same zones, nearly always males. It only shows with "Not found" on.

### Improved

- **General:** the history file no longer keeps growing. The last few days keep every save, and older days become a day summary in the timeline. Kills, notes, marked points and the population chart do not change. Before the first cleanup, the app keeps a copy of the history.
- **General:** the Members title, in the herd panel, shows the total number of animals.
- **HS3:** bears, cougars, bobcats and foxes you shot but have not harvested yet show as "Shot, not harvested yet".

### Fixed

- **HS3:** some bears, cougars, bobcats and foxes showed up in the wrong group of zones or had no panel on the map.

## 1.0.11 — 2026-12-27

### New

- **General:** in the herd notebook, a bullet next to the age marks a living animal that has already been shot. It only shows with "Not found" on.
- **WOTH2:** the map shows the equipment you left in the world: tent, tripod, blind, decoy and vehicle. The Equipment option, under Show, turns it on and off.

### Improved

- **General:** the Herds screen remembers your last filters and the list order, separately for each save, even after you close the app.
- **General:** the color picked in a note also paints the animal icon on the map, not just the outline.

### Fixed

- **General:** Dashboard, Map, History and Herds, when opened right after the app started, could get stuck on the "No saves imported yet" notice. They now load on their own as soon as the saves are read.
- **WOTH2:** an animal you shot but have not harvested yet shows as "Shot, not harvested yet". Before, it looked as if it had simply left the save or, in some cases, stayed among the living.
- **WOTH2:** some herds showed no need zones on the map.

## 1.0.10 — 2026-12-26

### New

- **General:** in the Kills tab of the Dashboard, the Taxidermied animals list shows the ones you had taxidermied, with date, weapon and ammo, shots, distance, weight, fitness and the trophy: stars and score in WOTH2, medal in HS3. Click an animal to see each shot and, in WOTH2, the measurements.
- **General:** the Species filters on the map and on the Herds screen accept more than one species at the same time. On the Herds screen, the list shows only the species of the chosen map.
- **HS3:** on the map, a star marks the herds and groups with at least one animal above 90% genetic potential. It doesn't show for Ranger.
- **HS3:** the herd panel shows the recommended calibers for the species, split into rifle, shotgun, and bow and crossbow. Only these give the caliber points in the hunt.
- **HS3:** the herd panel shows whether you are carrying a recommended caliber for the species: green check when one of your equipped weapons fits, red X when none does.
- **HS3:** next to the license you see how many animals it still covers, such as "3 of 4 left", or that it is unlimited.

### Improved

- **General:** on the Dashboard, the By weapon chart shows the caliber next to the weapon. A weapon used with more than one caliber gets one bar for each.
- **General:** in the herd panel, the explanations of each list fold and unfold with it. For Ranger, the member list can be folded too.
- **General:** the Support screen explains better when the badge appears and when the name enters the credits, which gained one more supporter and are now listed one below the other.
- **HS3:** bears, cougars, bobcats and foxes appear together with the herds, on the map and on the Herds screen. The Birds and other animals option became Birds and small animals and hides only birds, rabbits, hares and prairie dogs.

### Fixed

- **HS3:** clicking an animal without a herd (bear, cougar, bobcat, fox, rabbit, hare, prairie dog and birds) shows its zones on the map, as herds already did. Clicking the zone opens the animal's panel.

## 1.0.9 — 2026-12-23

### New

- **WOTH2:** the Herds screen has a new Indicator column, with a filter: ▲ when at least one living animal has 4 or 5 stars and ▼ when all have fewer than 3. The ≈ sign means it is the app's estimate.
- **HS3:** the same Indicator column: ▲ when at least one living animal has High or Very high genetic potential and ▼ when all are Medium or lower.
- **HS3:** the herd panel shows whether you have a license for the species on that map: a shield with a green check or, when it has run out, with a red X.

### Improved

- **General:** the note that rare coats of living animals only show with "Not found" on is now at the top of the notebook.

### Fixed

- **General:** the "database is locked" read error, which could show up right after updating the app if the game saved while the history was being checked.
- **HS3:** some albino, melanistic and piebald animals showed without their coat, even with "Not found" on.
- **HS3:** a rare-coated animal that was shot but not harvested yet stayed among the living members of the herd.

## 1.0.8 — 2026-12-23

### Fixed

- **HS3:** the "this does not look like the same save" notice could still come back after every kill for players with many kills. Now, as long as the save is from the same game, the app keeps reading without asking and keeps in the history the kills the game drops. The notice is left for another game or an older copy of the save.

## 1.0.7 — 2026-12-23

### Improved

- **HS3:** when the save is from the same game but has other kills (for example, because of Steam Cloud), the notice also offers "Keep and continue", which does not delete the history.

### Fixed

- **HS3:** players with many kills could see the "this does not look like the same save" notice without having changed saves. The game keeps a limited number of kills per map and drops the oldest ones; the app now keeps reading and keeps those kills in the history. If you chose "Do not read this save", reading resumes on its own.

## 1.0.6 — 2026-12-22

### Improved

- **WOTH2:** the best trophy of a herd, in the panel and on the map, counts only living animals. Animals harvested or gone from the save no longer count.
- **WOTH2:** on the map, the star badge sits right next to the herd icon.
- **General:** an animal in its last year of life shows the same skull on the map, in the notebook and in the lists.

### Fixed

- **HS3:** the last-year-of-life mark now follows only each animal's own lifespan, as the game does. It used to look at the species' maximum age too and missed animals that were about to die.
- **HS3:** in the "No longer in the save" list, an animal that died of old age still appears, now with the reason "In the last year of life". It used to show as "Shot, not harvested yet".
- **WOTH2:** in the herd panel, the ✓ column could stick out and create a scroll bar at the bottom.

## 1.0.5 — 2026-12-22

### New

- **General:** a ✓ "Checked this year" column in the herd notebook, to mark the animals you have already seen in the game year. Setting the stars also ticks it, and when the year turns every mark is cleared for a new round. Available in Intermediate (both games) and in Ranger (Way of the Hunter 2).
- **General:** a "Still to check" filter on the map and on the Herds screen, with the number of animals checked in each herd.
- **General:** "Gildão Hunter" is the first supporter in the credits of the Support the project screen. Thank you!
- **WOTH2:** in Ranger, when you choose an animal from the save, the sheet is filled in with its sex, age, fitness and age class.
- **General:** a "Me" button on the map, which takes you to where you are (position in the last save).

### Improved

- **WOTH2:** in Ranger, the animals you already wrote down at another level show up as herd members, with a letter and their current age and fitness.
- **WOTH2:** in Ranger, when the save confirms the harvest, the member leaves the list of noted animals and stays only among the harvested ones. The note is kept.
- **WOTH2:** an animal's sheet opens at the top of the panel, with no need to scroll, and the list of animals from the save goes from oldest to youngest and, at the same age, from highest to lowest fitness.
- **General:** the supporter credits are now numbered.

### Fixed

- **WOTH2:** the colors of main (yellow) and secondary (orange) roads were swapped compared with the game map.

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
