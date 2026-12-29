# ER Comp Simulator

A tool for planning team compositions ("comps") for Eternal Return.

> ⚠️ This is a beta version. You may run into bugs or parts that don't work properly.

[日本語](./README.md) / [English](./README-en.md) / [한국어](./README-ko.md) / [繁體中文](./README-zh-TW.md)

## What you can do

- Register players and manage which characters (subjects) they play
- Register teams (multiple teams are supported)
- Build comps for each team, with an optional RouteID and weapon for each character
- Export / import team and player data
- Look up saved comps by character (Find comps)
- Filter the character list by category icons (Tank, Fighter, Assassin, Mage, Ranged DPS, Support)
- Get comp suggestions for 3 players of your team, based on pro play (Suggest comps), including which character to practice next. Suggestions can be added to your team as comps
- See which players of your team can use each character in a table (Pool table)
- Copy comps as an image and paste them into Discord, etc. (one comp, or all comps of the team)
- Dark mode (toggle at the top of the screen)
- Use the app in Japanese, English, Korean, or Traditional Chinese (searching characters works with names in any language)

## Getting started

For Windows 11 (64-bit). **You do not need to install .NET separately** — the app is a single exe that includes everything it needs. Just download and run it.

1. On first launch, a **language selection screen** appears. Choose your language (you can change it later inside the app).
2. A team with a placeholder name is created for you.
3. Your data is stored next to the app (exe): `ertool.db` (data) and `settings.json` (language and other settings).
  - Beta-007 adds weapon data to `ertool.db` (it is updated automatically on launch, and your existing data is kept). If you might go back to Beta-006 or earlier, back up `ertool.db` before updating.

Sample data is available in the [`Sample/2026-KEL`](./Sample/2026-KEL) folder of this repository.
The pro comps in this sample (2026-KEL) are built into the app as the data for [Suggest comps](#suggesting-comps-from-pro-play).

The screen is laid out as: **Player area** on the left, the **character list** at the bottom center, and the **Team area** on the right.

---

## Registering players

<img src="./image.png" alt="Screen overview" style="zoom:30%;" />

- Press "Add player" to register a player name and a Dak.gg player name.
  - For Dak.gg, enter **only the [player name] part** of `https://dak.gg/er/players/[player name]` (the app builds the URL when it opens it).
  - Pasting the full URL also works. It is converted to just the player name when you save.
  - The player name doesn't have to match the Dak.gg name. Use whatever name is easy to recognize.
  - Player names must be unique (case-insensitive).
- You can also add a player who is already registered in another team (players are shared across teams).

### Buttons in the Player area

| Button | What it does |
| --- | --- |
| 💾 Floppy disk | Saves the player data |
| ⚙ Gear | Player settings: delete data, import, etc. |
| 🌐 Globe | Opens Dak.gg in your browser (unavailable if no Dak.gg player name is registered) |
| ⤴ Share icon | Exports the player data (for sharing with others) |
| ✕ Cross | Removes this player from the team |

### Assigning characters to a player

- **Drag and drop a character image** from the list at the bottom center into the Player area.
- To remove one, **right-click** it in the Player area (there is no confirmation).
  - It is also removed from the comps that use it. Press **Ctrl+Z** to undo.
- Use the filter box to **search characters by name**. A match in any language works (for example, "Ay" finds Aya). Hiragana and katakana are treated the same, and several words separated by spaces must all match.
- Press a **category icon** below the filter box to show only the characters in that category.
  - Only one category can be selected. Pressing another icon switches to that category, and pressing the selected icon again clears it.
  - Hover over an icon to see the category name (Tank, Fighter, etc.).
  - Used together with the name filter, only characters that match both are shown.
  - Some characters belong to more than one category (for example, Aya is both Mage and Ranged DPS).

### Swapping players

- **Drag a Player header (the name bar) onto another Player slot** to move the player there.
- If another player is already in that slot, they are removed from the team, and their assignments are removed from the comps. Press **Ctrl+Z** to undo.
- Dropping onto an empty slot simply moves the player.

---

## Teams

### Controls on the right

- **Team name**: click the team name in the header to edit it directly (Enter to apply, Esc to cancel). Team names may be duplicated.
- **Team combo box**: switch between teams. Use "+" to add a new team.
- **💾 Floppy disk**: saves the team. **At least 3 players (already saved)** are required.
- **⚙ Gear**: team settings, such as deleting the team.
- **⤴ Share icon**: exports the team. The linked players are exported together. Use it to share with others.
- **"+" at the bottom**: adds a comp. Switch between comps with the tabs on the left.
    - When there are too many comps to fit, a horizontal scroll bar appears under the tabs. Drag it, or use the mouse wheel, to move left and right.

### Putting characters into a comp

- **Drag and drop characters** from the Player area into the comp.
    - Double-click to remove an assignment.
    - For the same player, drag another character to swap it in.
- The three slots of a comp are ordered by the **number of the Player on the left**.
- Even with the same set of characters, comps are **separate if the players are different**. Only a comp whose characters and players are exactly the same counts as a duplicate and cannot be saved (the order does not matter).
- If you remove a character from a player's pool, it also disappears from the comps.

### RouteID

- Each comp slot has a **RouteID** field (an integer of 1 or more) below the player name.
- It's optional, and the same number can be used in several slots.
- Press Enter or move focus away to apply it.

### Weapons

- When you put a character into a comp, a **weapon** square appears at the bottom right of the character image.
  - **Characters with only one weapon**: that weapon is shown automatically (it cannot be changed).
  - **Characters with two or more weapons**: it starts as an empty slot with a red ×. Click it to open a selection panel right there.
    - The × on the left means "no weapon". The available weapons follow in order.
    - Hover over a weapon to see its name in the current language.
    - Click a weapon to set it. Click outside the panel to cancel and close it.
- Choosing a weapon is optional. You can save without one.
- If you swap in a different character, the weapon is reset (placing the same character again keeps it). Removing a character from a comp also removes its weapon.
- Weapons are included when you save, export, and import teams. A player's pool of characters has nothing to do with weapons.
- **Weapons are not part of the duplicate check.** A comp with the same characters and the same players that differs only in weapons counts as the same comp (a duplicate) and cannot be saved.

#### Notes about weapons

- **Alex** is a character designed to have his equipment updated, so his weapon is fixed to Tonfa.
- **Echion** can only use the evolved weapons (Deathadder, BlackMamba, Sidewinder).

### Copying comps as an image

Copies comps to the clipboard as an image, ready to paste into Discord and other apps.

- **"Copy as image"**: copies the comp you are viewing.
- **"Copy all comps"**: copies all comps of the team as one image. Comps with no characters are skipped.
  - The image is a table with one row per comp and one column per player, so you can see who plays what at a glance.
  - Player columns follow the Player number order on the left. The cell is left blank for a player who is not in that comp.
  - With many comps (9 or more), the table is split and placed side by side.
- The image shows the team name, comp number, characters, player names, weapons, and RouteIDs. Weapons and RouteIDs that are not set are left out.
- Unsaved changes are included.
- The colors follow the dark mode setting.

---

## Finding comps by character

Answer "which comps include this character?" across all your saved teams.

- The **"Find comps" button** at the top opens a separate window. You can keep using the main window while it is open.
- **Click characters** in the list on the left to select them (up to 3).
  - Use the box at the top to filter by name (any language works).
  - You can also filter with the category icons (they work the same as in the main window's character list).
  - Selected characters are shown at the top right. Click one to unselect it, or use "Clear" to unselect all.
- Comps that **include all the selected characters** are listed on the right.
  - Each result shows the team name, the comp number, and the three players with their characters and RouteIDs. The selected characters are highlighted.
  - Results are sorted by team name, then by comp number.
- Only **saved data** is searched. Changes you are still editing in the main window (not saved yet) are not included.

---

## Suggesting comps from pro play

Based on comps used in pro tournaments, the app suggests comps that fit 3 players of your team, and which character to practice next.

- The **"Suggest comps" button** (light bulb icon) at the top opens a separate window. You can keep using the main window while it is open.
- **Select 3 players** under "Players (this team)" on the left. If the team has exactly 3 players, all of them are selected from the start.
- There are two kinds of suggestions.
  - **Ready now**: all three characters are already in the players' pools.
  - **One more to practice**: two characters are ready, and the comp works once someone practices the remaining one. The character to practice is marked with a red frame and "Practice this".
- Each suggestion shows which player takes which character. The player who plays more characters of the same category is preferred for practicing.
- Suggestions are sorted: ready-now comps first, then by the number of pro teams that used the comp, then by how often it was used. The names of those pro teams are shown too.
- You can narrow down the list on the left.
  - **Pro data**: choose the tournament (2026-KEL is currently included), or "All tournaments".
  - **Who practices**: "All", "Ready now only (no practice)", or "<player> practices".
  - **Hide comps already in this team**: hides suggestions whose players and characters are exactly the same as a comp in your team (on by default). The same three characters with different players are not hidden.
- The players' pools are taken from **what you are editing in the main window** (including unsaved changes). If you edit the main window while this window is open, the suggestions update right away.
- Press **"Add to team"** to add a suggestion to your team as a new comp.
  - Nothing is written to the database until you save. Press **Ctrl+Z** in the main window to undo.
  - For "One more to practice" suggestions, the app asks first, then also adds the character to that player's pool. Players are shared across teams, so once saved this applies to their other teams too.
  - A comp that is exactly the same as one already in the team is not added.
- Weapons are not considered.
- When there are many suggestions, the top 100 are shown.

---

## Pool table

See which players of the current team can use each character.

- The **"Pool table" button** at the top opens a separate window. You can keep using the main window while it is open.
- The upper table shows the **number of usable characters per category**. Zeros are highlighted, so you can see which categories your team lacks.
  - The "Team" column counts each character once, even if several players can use it.
- The lower table is **characters × players**. A ✓ marks the characters a player can use, and the number of players is shown on the right. It is highlighted when only one player can use the character.
- You can narrow down the list on the left.
  - By name and category (the same as in the main window's character list)
  - **Show**: "All", "Usable by someone", "Usable by only one", or "Usable by nobody"
- The table shows **what you are editing in the main window** (including unsaved changes) and updates right away when you edit.
- This window is for viewing only. Edit in the main window.

---

## Saving and undo

- Changes are kept as a draft and are not written to the database until you save. While there are unsaved changes, **"Unsaved"** is shown.
- **Ctrl+S**: saves the open team and players together (Save all).
- **Ctrl+Z**: undoes the last action (redo is also available).
- Players and teams can also be saved individually.
- After you save a team, the comp you were viewing stays selected.
- If the same data was changed elsewhere first, you'll be asked whether to overwrite it.

## Dark mode

- Use the **"Dark mode" switch** at the top right to switch the app to a dark color scheme.
- On first launch, the initial value follows your Windows "app mode" setting.
- Your choice is saved in `settings.json` and used on every later launch (changing the Windows setting afterwards does not affect it).

## Language

- Switch language any time with the language selector in the app. No restart is needed.
- The translations are based on machine translation, so there may be mistakes.

---

## (For advanced users) Avoiding the "untrusted publisher" warning

A public key is included. Register it in your list of trusted keys.
