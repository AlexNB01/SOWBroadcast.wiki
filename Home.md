# SOWBroadcast Wiki

Huge thanks to [BroadcastGG / OW_Community_Modern](https://github.com/BroadcastGG/OW_Community_Modern)!  
This project draws inspiration from their fantastic community broadcast package. Many overlay ideas, layout choices, and workflows are based on their work.

---

# Quick Start

## Install
1. Download & Run [SOWBroadcast-Setup.exe](https://github.com/AlexNB01/SOWBroadcast/releases/download/v2.1/SOWBroadcast-2.0.0-Setup.exe).
2. The app installs into `C:\SOWBroadcast`. **(DON'T CHANGE THE INSTALLATION FOLDER)**
3. Always launch the app with **launch.bat**.

## Add OBS overlays
OBS → Scene Collection → Import → `C:\SOWBroadcast\sowbroadcastscenes.json`

## Install recommended OBS plugins
- [VLC](https://www.videolan.org/vlc/download-windows.html) (needed for VLC Video Source)

## Operate
- Fill **Match tab**: teams, abbreviations, logos, colors, players, bans, maps.  
- Fill **General tab**: Map count, host, casters, logos, theme, status text.  
- Fill **Draft tab**: select map pool shown in draft.html
- Fill **Waiting tab**: countdowns, waiting texts, and social links.  
- Fill **Standings**: Groups, teams, logos and results
- Fill **Bracket**: Import teams from standings, load a bracket and fill
- Click **Update** to push changes.  
- Use **Swap** to flip teams (includes map picks/scores).  
- Use **Reset** per tab to clear inputs.  

See the **GUI Reference** for field-by-field details.

---

# Overlays

All overlays are HTML/CSS/JS served by the app and updated via SSE. Every overlay animates in/out when OBS switches scenes (fade, slide, or drop depending on the overlay).

## Scoreboard (`scoreboard.html`)
- Left/right team slates with logo, name, and team color (defaults: T1 `#55aaff`, T2 `#ff557f`).
- Banned hero portraits on slate edges.
- Compact map section at top:
  - Past maps show `{logo} {ABBR} WIN`.
  - Current map shows `{logo} {ABBR} PICK`.
  - Number of maps set in **General tab**.
- Score strip updates from **Match tab** scores and swap state.

## Team Rosters (`team1.html`, `team2.html`)
- 5v5 layout.
- Players 6–8 automatically appear as smaller "Subs" if names are set.

## Caster Screens
- `singlecam.html`, `duorow.html`, `triorow.html` — minimal layouts with theme-colored edges.
- Caster names and status text are pulled from the **General tab** and update live via SSE.

## Transition (`transition.html`)
- Full-frame splash with a short entrance delay.  

## Replay (`replay.html`)
- Autoplays newest file in `Scoreboard\Replay\Playlist`.
- Keep Browser Source always loaded for instant playback.

## Waiting Screens
- **startingsoon.html** → "Starting Soon"
- **berightback.html** → "Be Right Back"
- **thankyouforwatching.html** → "Thank You for Watching"
- Features:  
  - Left column with main text, overlay logo, and optional countdown timer.  
  - Right side video area (1420×799).  
  - Scrolling ticker below video.  
  - Optional socials bar at bottom (chips with icons + full handles).

## Draft (`draft.html`)
- Scoreboard at top.
- Map cards grid with picks, wins, and bans.  
- Supports:
  - Highlighted map picks (team-colored borders).
  - WIN overlays with gradients + centered logos.
  - Ban icons at corners.
  - "Pick" badges for selected maps.
  - Empty-state notes when no maps are set.

## Map Draft (`MapDraft.html`)
- Alternative draft view with larger center text on map cards.
- Same data source as `draft.html`.

## Maps (`maps.html`)
- Full-series map overview.
- Each map card:
  - Placeholder when no map is set.
  - Displays per-map score, bans, and winning team highlight.
  - Captions under maps.
  - Supports up to 7 maps.

## Bracket (`bracket.html`)
- Displays the tournament bracket defined in the **Bracket** tab.
- Uses imported teams from **Standings** and updates after **Update**.

## Standings (`standings.html`)
- Shows group tables and results configured in the **Standings** tab.
- Drives team imports for the **Bracket** tab.

---

# GUI Reference

## Match tab
- **Team 1 / Team 2**
  - *Name*, *Abbreviation*, *Score*, *Team Color*
  - *Load Logo…* (default path `Scoreboard\Temp\Team Logos`)

- **Players 1–8**
  - Fields: Name, Role, Hero
  - Players 6–8 shown as "Substitutes" on rosters.

- **Maps**
  - Add up to 7 maps.
  - Per-map fields: Name, scores, pick (T1/T2), completion status, bans (T1/T2).
  - Scoreboard and overlays update dynamically.
  - Feeds match data to `scoreboard.html`, `maps.html`, and `draft.html`.

- **Buttons**
  - **Update** — saves `Scoreboard\Match\*` and pushes updates.
  - **Swap** — flips teams and map data.
  - **Reset** — clears only this tab.

## General tab
- *Host*, *Caster 1*, *Caster 2*.
- *Status text* (shows on overlays like Maps/Draft).
- *Overlay Logo* and *Transition Logo* (default: `Scoreboard\Temp\Broadcast Logos`).
- *Color Theme* with 8 slots:
  - Primary → background behind text.
  - Secondary → main text color.
  - Tertiary → accents, "vs" backgrounds, etc.
  - Quaternary → background behind scores in non-ingame scenes.
  - Quinary → bracket/away/social label text.
  - Senary → message font color (away/bracket).
  - Septenary → stinger primary background.
  - Octonary → stinger trailing background.
- **Update** — writes `Scoreboard\General\*`.
- **Reset** — clears only this tab.

## Draft tab
- Select maps shown in `draft.html`.

## Waiting tab
- *Videos Directory* — folder with looping videos. Suomi OW highlights can be downloaded from [here](https://drive.google.com/drive/folders/17rejGGozPrFVTmtVFBdsPO31HZsTpOE_?usp=sharing)
- *Countdown Timer* — set duration with **+/−** adjustment buttons; colored display shows remaining time. Controls: **Play**, **Stop**, **Reset**.
- *Texts*:  
  - **Starting Soon**  
  - **Be Right Back**  
  - **Thank You for Watching**  
- *Socials* — add Twitter, Twitch, YouTube, etc. (shown as chips with full handles in overlays).
- **Update** — saves waiting screen data.  
- **Reset** — clears waiting tab fields.

## Standings tab
- Add groups, teams, logos, and results for `standings.html`.
- **Update** — writes standings data for overlays and bracket imports.
- **Reset** — clears standings tab fields.

## Bracket tab
- Import teams from **Standings**, select a bracket file, and assign teams to slots.
- **Update** — writes bracket data for `bracket.html`.
- **Reset** — clears bracket tab fields.

## Team Import/Export
- Per-team export/import: `Scoreboard\Teams\*.json`.
- Excludes color and score.

# Replay
1. Save the exported clip as:
   `Scoreboard\Replay\Replay Replay.mp4`
2. SOWBroadcast will copy it to:
   `Scoreboard\Replay\Playlist\{n}-Replay-Replay.mp4` (incrementing numbers)

Correct settings:
Output -> Replay Buffer
<img width="787" height="105" alt="image" src="https://github.com/user-attachments/assets/89fb3832-e9c5-4e18-9600-167538baac27" />

Output -> Recording
<img width="769" height="147" alt="image" src="https://github.com/user-attachments/assets/b246dfd2-b8eb-47a6-9a18-037faa230162" />

Advanced -> Recording
<img width="769" height="189" alt="image" src="https://github.com/user-attachments/assets/b0123bb3-cd6a-4962-9580-6cf9eee2e9ec" />
