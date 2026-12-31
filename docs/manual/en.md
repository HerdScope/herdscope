# HerdScope manual

HerdScope reads the saves of your hunting games and shows maps, herds and need zones. It works with **Way of the Hunter 2** (WOTH2) and **Hunting Simulator 3** (HS3), on Windows.

> HerdScope only reads the saves and never changes the games. The only exception is swapping a save in Settings, which happens only when you ask. It is an independent project, not affiliated with the studios that make the games.

## Installing and getting started

1. Open the HerdScope installer. Windows may warn about an unknown app; make sure the file came from the official HerdScope page before you continue.
2. The first time the app opens, choose the language and your level. You can change both later.
3. Play as usual. Existing saves are read right away and appear on the **Home** screen.

Keep HerdScope open while you play: it reads the save a few seconds after each time the game writes it. If it is closed, it reads only the latest save when you open it, and the history is less detailed.

The menu on the left can show only the icons, to leave more room: click **Collapse menu**, next to the app name. Hover over an icon to see the name of the screen, and click **Expand menu** to bring the names back. HerdScope remembers your choice.

### If your saves do not appear

- Open the game and play until it saves.
- In **Settings**, under **Saves**, check that the folder is right. Use **Choose folder…** if the game saves somewhere else, or **Add folder…** to follow more than one.
- Check that the save is ticked in the list of saves found.

### Subfolders and saves in Settings

Each save subfolder found has its own block, with its path (the Steam account number is shortened):

- **Change subfolder…** makes the app read that save from another folder. The folder can have any name, as long as it has the game's save file. The history and notes are kept.
- **Friendly name** is the name of the save on every screen.
- **Level for this save** and **Spoiler mode** apply only to that save. This way, a save played with no help always opens as Ranger and without spoilers, and your main one stays as you left it.
- **Remove from the app…** is the trash button at the end of the line of a stored save. It deletes their kills, population history and notes from HerdScope. The game's file is not changed, and a copy of the database is kept first. The save in use cannot be removed.

The save chosen at the top of a screen applies to all of them: Dashboard, Map, Herds, Missions and History open on it until you choose another, even after closing the app. If a swap takes it out of the game's folder, the screens move to the save that took its place. The map works the same way, with one choice for each save. The Map screen always shows one: with **All** chosen on the others, it opens on the last one you viewed.

### Swapping saves in the app

You can have more than one save in the same subfolder (your main one and a test one, for example) and swap them without touching the files. In **Settings**, under **Saves**:

- **Swap to this save…** is the arrows button at the end of the line of a stored save.
- **Swap for another file…** puts in the folder a save that the app does not know yet. After the swap, HerdScope asks what to do with it: use **Follow as another save**. The file can be `SaveData.nrgs` (WOTH2), `saveslot_0.sav` or another slot's (HS3), or a `.zip` with one save inside.

Before allowing the swap, the app checks that:

1. The game is closed. While it is open, the swap is blocked.
2. Steam Cloud is off for the game. If it is on, it may undo the swap or erase progress. To turn it off: in Steam, right-click the game, go to Properties > General and turn off Steam Cloud. If the app cannot tell, it asks you to check.
3. There is a file to put in. The app uses the copy it kept. If the save was swapped by hand before, there is no copy yet, and you choose the file.

When you click **Swap now**, the save in use is copied and the copy is checked; only then does the other one take its place. If something goes wrong, the game's file stays as it was. The copies are in the `saves-guardados` folder, inside HerdScope's data folder: one for each save, always the most recent. **Remove from the app…** does not delete the copy.

In HS3, only the slot's file is swapped. The game's menu may show the credits and date of the previous save until the game saves again.

## User levels

The level decides how much the app shows and how much you discover and write down. Changing it never deletes notes.

- **Novice**: the app shows everything the save has about each herd. You follow along and can add a note and a color.
- **Intermediate**: shows the same and lets you adjust each animal: status, tags, favorite, notes and, in WOTH2, stars.
- **Ranger**: the map does not tell you how many animals are in a herd or which is the best. In WOTH2 you build the notebook by hand, with members, a full sheet and a diary; the animals you already wrote down or checked in Intermediate show up as members. HS3 does not have this notebook yet: there is only the herd note.

What you write takes priority over the save. The exception is the star rating of a kill, which changes to the game's when it is higher than yours.

## Home

Shows a card for each save, with the date of the last import and its status:

- **Up to date**: everything the game saved has been read.
- **Waiting**: there is a new save to read.
- **Read error**: the file could not be read. Try **Import now** after the game saves again.
- **Not followed**: you unticked this save in the settings.
- **Save replaced** or **Reading paused**: see below.
- **Stored**: another save is in its place in the folder. Its history and notes are still there to look at.

### When the save is replaced

If the save file becomes another game, a new game or an old copy, HerdScope stops reading and asks what to do:

- **Follow as another save**: creates a new record just for the current file, with its own history and notes. The previous one is stored. When its file returns to the folder, the app recognizes it and goes back to it on its own.
- **Clear and start over**: deletes this save's history and notes and reads the current file. A copy of the database is kept first.
- **Do not read this save**: leaves everything as it is. Reading resumes on its own when the original save is back.
- **Keep and continue**: shown when the file is an older copy of the same game (for example, after choosing a version in Steam Cloud). Use it if you will keep playing with that copy. The history stays.

In HS3, the game keeps up to 500 kills per map and drops the oldest when new ones come in (the taxidermied ones stay). That does not count as a replaced save: as long as the save is from the same game, HerdScope keeps reading and keeps in the history the kills it already knew.

## Dashboard

![Dashboard with the population of each species in the last import](img/en/painel.webp)

The **Population** tab shows the animals in the last import, by species, with males and females, and how they changed over the imports. Click a species to see only that one.

The **Kills** tab shows your statistics, with filters for period, map and species:

- records by species, best trophy and longest shot;
- kills by weapon (with the caliber), ammo, weather, distance and time of day;
- **Taxidermied animals**, the ones you had taxidermied;
- **All kills**, the full list.

**Taxidermied animals** shows the date, weight, distance, shots, weapon and ammo, fitness, hunt rating and the trophy: stars and score in WOTH2, score and medal in HS3. Click an animal to see each shot and, in WOTH2, the trophy measurements. In WOTH2, only taxidermied animals have their shots kept in the save.

In HS3 the save also keeps each shot. That is why you see your average for each scoring item, in **Where you lose hunting points**, and the shots of each kill. Only shots that hit the animal are included.

## Map

![Map with herds, habitat borders and discoveries](img/en/mapa.webp)

Choose the save and the map at the top of the screen. Under **Show**, turn on and off what appears: herds, zones, animals, kills, your points, equipment (WOTH2), the player and the game's points of interest. The **Filters**, **Panel** and **Calendar / Forecast** buttons hide parts of the screen to make the map larger. In the **Species** filter you can tick more than one at the same time. The map stores these choices on this computer and keeps them when you change screens or reopen the app; the species and "Still to check" belong to each map. When you open a herd from another screen, the map comes with the default filters, so nothing hides the herd; your choices come back when you open the map from the menu.

- Click a herd to see its zones and notebook. In HS3 this also works for birds and other animals without a herd, such as the bobcat, the fox, the cougar and the bear. Those four count as herds; **Birds and small animals** shows or hides only birds, rabbits, hares and prairie dogs.
- Right-click a herd to open its note. When the panel opens, the map centers the herd you chose, and its icon becomes larger than the others, with a gold outline. The color you pick there paints the herd icon on the map.
- Use **Game filters** to choose which types of points of interest appear and to turn on region names, roads and the map fog. In WOTH2, the region name comes with the habitat type: public or private.
- Click **Me** to move the map to where you are. The arrow is the same as in the game and points where you were looking. Position and direction come from the last save, not in real time. Without the game installed, a yellow dot appears instead of the arrow.

### Map image

The image does not come with HerdScope: it is taken from the game installed on your computer and stays there. Click **Prepare map image** the first time. If the game is not found, choose its folder in **Settings**. Without the game installed, the points appear with no background.

### Need zones

Each herd has zones for resting, feeding and drinking, and the panel shows when the species uses each type. Times follow the game clock.

- A dashed outline is a zone you have not found in the game yet.
- In WOTH2, the size of the circle is the area of the zone. For a few herds, such as mission herds, the game gives only the center, and all circles have the same size. The stronger shade is a zone the herd uses often; the lighter one is rarely visited.
- In HS3, the circle marks only the center of the zone.
- In HS3, feeding and drinking share one active period: the animals switch between the two.
- In HS3, with **Not found** on, the panel shows how many animals were in each type of zone in the last save, and the zone in use has a stronger fill on the map. For resting both zones are marked, because there is no telling which one it is. If the animals were on the move, or if there is any doubt, nothing is shown.
- In HS3, some animals, nearly always males, live outside the herd and use the same zones. With **Not found** on, they are listed right after the members, under "Without a herd, in this group's zones", with the zone from the last save. They may be far from the others and do not count as members.

### What you have not found yet

The map starts by showing only what you have already discovered in the game. Turn on **Not found** to see the rest. To keep it always on, use **Spoiler mode** in the settings.

### Your points

Use **Mark point** to save a stand, a sighting or any other point, with a name and a note. Drag the marker to move it. These points exist only in HerdScope, not in the game.

### Equipment on the map

In WOTH2, **Equipment** shows what you left on each map: tent, tripod stand, hunting blind, decoys and the vehicle. Hover over an icon to see its name. Positions come from the last time the game saved; what you pick up leaves the map on the next save.

### Clock and weather forecast

Below the map you see the date, time and weather forecast from the last time the game saved. In WOTH2, each weather change shows how long until it happens, in hours and minutes, and the game time when it happens; the game shows the weather every 2 hours, so a change can fall between two of its lines. In WOTH2 each year has 3 days. When the year turns, animals in their last year of life die and new ones are born, depending on the state of the species in the habitat.

## Herd notebook

![Notebook of a herd, with the age, fitness and stars of each animal](img/en/caderno.webp)

Opens when you click a herd. It shows the living members, from oldest to youngest, and then the ones no longer among them, in separate lists, each with its total in the title. Only the lists that have an animal show up. Click a list's title to collapse or open it. The choice applies to every herd and is kept the next time you open the app.

The lists of animals no longer among the members:

- "Shot, not harvested yet": hit by a shot, dead and not harvested yet. All of them show up. Once the game records the harvest, they move to the harvested list.
- "Harvested": the ones you shot and harvested.
- "Died in the last year of life": left the save with no harvest recorded while in the last year of life. The 20 most recent show up, split by the save they were no longer in.
- "No harvest recorded": left the save before the last year of life, with no explanation in the save. The 20 most recent show up, split the same way, along with the ones you wrote down.

All of them except the harvested list need "Not found" on. With it off, only the animals you wrote down show up, under "Written down but no longer in the save".

If the game removes the carcass before the harvest, the animal moves to "Died in the last year of life" or "No harvest recorded", depending on its age. If the game does not save between the shot and the harvest, it goes straight to the harvested list. In HS3, bears, cougars, bobcats and foxes live without a herd and stay in the not harvested list only while the carcass is in the save.

- The bullet next to the age marks an animal hit by a shot and still alive. It only appears with "Not found" on.
- In WOTH2, a red drop in place of the bullet marks a mortally wounded animal: it is still alive and may get up and run, but it should die from the wound. It stays among the members until it dies; then it shows under "Shot, not harvested yet". It also only appears with "Not found" on.
- The estimated size (WOTH2), below the members, is the number of animals the game gives the herd with the current state of the species in the region. Next to it is the range for each state possible there, with the current one highlighted. The game refills the herd up to this number, so it can have fewer animals after harvests, or more when the state has dropped. In public regions the species has a cap and never reaches Thriving. Some herds, such as those of a single animal, have the same size in any state.
- **Fitness** (WOTH2) or **Genetic potential** (HS3) is the genetic quality of the animal. The highest in the herd is highlighted.
- In HS3, a star without a number on the map marks the herds and groups with at least one animal above 90% genetic potential. It does not show for Ranger.
- **Best trophy** is the highest number of stars written down among the living animals of the herd. It is the same as the ★ badge on the map. Animals harvested or gone from the save do not count.
- **In the last year**, with a skull, marks an animal that is close to dying of old age. In WOTH2, it dies when the year turns. In HS3, each animal has its own lifespan and dies on the day it reaches it, within one year (72 game hours): an older animal can outlive a younger one in the same herd.
- **License** (HS3) shows a shield with a green check when you have a license for the species on that map, and with a red X when you have none left. A license runs out with use and has to be bought again in the game. Next to the shield you see how many animals it still covers ("3 of 4 left") or that it is unlimited. It reflects the last game save.
- **Equipped caliber** (HS3), right below, shows a green check when one of the weapons you carry has a recommended caliber for the species, with its name, and a red X when none has, with the calibers you carry. Changed weapons in the game? The panel updates on the next save.
- **Recommended calibers** (HS3) lists the ammo the game suggests for the species, by weapon type. Only these give the caliber points in the hunt score.
- The rare coat always shows for harvested animals. For living animals it only shows with **Not found** on, so the surprise is not spoiled.
- **Tags** help you plan: **Watch**, **Let grow** and **Harvest**.

### Checking the animals each year

The ✓ column in the notebook marks the animals you have already seen in this game year, so you know which ones you still have to look for. It is available in Intermediate, in both games, and in Ranger, in WOTH2.

- Tick the box next to the animal. In WOTH2, setting the stars also ticks it.
- When the year turns on that map, every box is cleared and a new round starts. In HS3, the animals' year also lasts 72 game hours.
- The herd panel and the herd list show how many have been checked. In Ranger, the count is out of the members you wrote down.
- The "Still to check" filter, on the map and on the **Herds** screen, leaves only the herds with animals to check.

### Ranger notebook

- On a member's sheet, choose the animal under "Linked save animal": the app fills in sex, age, fitness and age class with what the save tells. The rest is up to you.
- The list shows the current age and fitness of the linked animal.
- When the save confirms the harvest, the member leaves the list and stays only among the harvested ones. Your note is kept and opens when you click the harvested animal.

### Symbols next to the stars

Stars apply only to WOTH2. HS3 has medals instead of stars.

- The ≈ sign is an estimate by the app, based on similar kills of yours. It can be wrong.
- The ? sign means there is little data. The estimate improves as you harvest more.
- The ✎ sign means stars you wrote down or brought from Toybox.

## Herds

![List of herds on every map, with the filters](img/en/rebanhos.webp)

Every herd in the save, on every map, in one list. Filter by species (you can tick more than one at the same time), state in the habitat, note, indicator, animal in the last year or animals still to check.

The **Indicator** column sums up the quality of the living animals in the herd:

- In WOTH2: ▲ when at least one animal has 4 or 5 stars; ▼ when all have fewer than 3. The ≈ sign means the arrow comes from the app's estimate, which can be wrong. There is no arrow when the best has 3 stars, when the estimate is not clear or when a young animal may still become a good trophy.
- In HS3: ▲ when at least one animal has High or Very high genetic potential; ▼ when all are Medium or lower.

At the Ranger level, the column is not shown.

Click the animal (or anywhere on the row) to go straight to the map: it opens on the right map, centered on the herd's position, with the herd selected and its notebook open at the side. The same works for lone animals. When you go back to **Herds**, the list keeps the same filters, order and page.

The filters and the order are stored on this computer, separately for each save: when you close and reopen HerdScope, the screen comes back as it was. Use **Clear filters** to see everything again.

## Missions

![Mission open on the Missions screen, with the button that leads to the herds on the map](img/en/missoes.webp)

The WOTH2 missions and challenges and the HS3 contracts, with the progress from the last save. Choose between **All**, **Pending** and **Completed**, filter, or search by name. The list is grouped by type; click a group's title to collapse or expand it. Click a mission to see its objectives, requirements and reward.

The names and descriptions come from the game installed on your computer. Without it, the list shows only the objectives.

### From the mission straight to the map

Need a mature male, or an animal with a certain fitness? HerdScope shows you where to look:

1. Open the mission or contract.
2. On the objective, click the button that says how many match, such as "Show the 6 matching herds on the map".
3. The map opens with those herds highlighted and the others faded. Hover over one of them to see how many animals match.
4. Click **Remove highlight** to bring the map back to normal.

![Map with the herds that match the mission highlighted](img/en/missoes-mapa.webp)

What the app checks:

- In WOTH2: sex, life stage, fitness and stars. The stars are the ones you wrote down or, without them, the app's estimate.
- In HS3: age, sex, genetic potential and minimum weight. The save does not have the weight of a living animal: the app predicts it from the species, sex and age, and it can be wrong.

Good to know:

- Only the herds you have already found are included. To include the others, turn on **Not found** on the map.
- The button shows up on missions you have not completed yet. If an HS3 objective asks only for the species, use the **Species** filter on the map. HS3 contracts that ask for a medal do not have the button.
- In HS3, the save does not list birds, rabbits, hares and prairie dogs one by one, so the app cannot tell where a matching one is.
- At the Ranger level, the option is not shown: finding the right animal is up to you.

### Your progress

The card at the top of the screen sums up where you stand. In WOTH2, it shows your rank, level, the XP you still need, your money and what the next level unlocks. In HS3, it shows your money, Field Points and reputation with each character.

## History

![Kill log with search, filters and export](img/en/historico.webp)

The **Timeline** shows what changed between one save and the previous one: births, animals that arrived as adults, kills and deaths of old age. The save does not record the cause of death, so some animals appear as unexplained.

To keep the history file from growing too much, the last few days keep every save, and older days keep only the last one: the timeline shows a "Day summary". Kills, the population chart, notes, marked points and the animals not found do not change. The cleanup runs by itself when the app opens.

The **Kill log** has search, filters and the **Export CSV** button, which writes the list to a file for Excel.

## Settings

- **User level**: change it whenever you like.
- **Saves:** the folders of each game, which saves to follow and a friendly name for each one.
- **Game installs**: where the map image comes from.
- **Spoiler mode**: opens the map already showing what is left to find.
- **Units:** metric or imperial.
- **Language:** Portuguese or English. It also changes dates, numbers and the CSV file.
- **Import Toybox notes**: WOTH2 only. Under **Save that receives the notes**, choose which save gets them; it can also be a stored save. Shows a preview and saves only when you confirm. Nothing is deleted, and the other saves do not change.
- **Updates**: finds and installs new versions of HerdScope.

### Updating HerdScope

1. Click **Check for updates**. If there is a new version, you see what changed in it.
2. Click **Download and update**. HerdScope backs up your history, closes, installs and opens again.

With **Look for a new version when the app opens**, which is on by default, HerdScope tells you in the menu when a new version is out. Nothing is installed unless you ask. Turn it off to have the app use the internet only when you click **Check for updates**.

## Support the project

HerdScope is free and complete for everyone. If you want to support it, open **Support the project** in the menu or at the bottom of the Home screen:

- Pix, for people in Brazil: use the QR code or the **Pix copy and paste code** in your bank app and choose the amount.
- PayPal, from any country: **Donate with PayPal** opens the page in your browser.

After donating, send the receipt to the email shown on the screen, saying whether you want to appear in the credits and with which name. You will get a supporter code by email: paste it into **Supporter code** and click **Confirm code**. The supporter badge appears in the app, and your name goes into the credits from the next version on. The code is checked on your computer, without internet.

## Your data

- The history, notes and settings stay on your computer, in the folder shown at the bottom of the Home screen.
- Your player name and your Steam ID are not stored in the history.
- HerdScope only uses the internet to look for and download new versions, from its page on GitHub. No data from your saves is sent.
- Uninstalling HerdScope does not delete the history. To delete everything, remove the folder after uninstalling.
- The `copias` folder keeps the 2 most recent copies the app made of the history: before the first cleanup and before actions that delete or update data.
- To make a backup, close HerdScope and copy the whole folder.

> Do not send your saves to other people or attach them to bug reports: they contain your Steam ID.

## Frequently asked questions

### Can HerdScope damage my save?

No. It only opens the files for reading.

### Does the data change while I play?

It changes each time the game saves, not in real time. What happened after the last save does not appear yet.

### I see a notice about a map that is not supported yet. What now?

Your save has a map this version does not show. It is still being stored, and its history will appear when a new version adds the map.

### The zones do not match the game

A game update can change the zones. When HerdScope notices that the installed game is a different version, it tells you on the map.
