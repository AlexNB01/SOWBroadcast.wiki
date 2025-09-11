Huge thanks to the people who created [BroadcastGG / OW_Community_Modern](https://github.com/BroadcastGG/OW_Community_Modern)! This project draws inspiration from their fantastic community broadcast package! Many of my overlay ideas, layout choices, and workflow expectations were shaped by exploring their work.

# Quick Start

## Install
1. Download & Run [SOWBroadcast-Setup.exe](https://github.com/AlexNB01/SOWBroadcast/releases/download/v1.0.0/SOWBroadcast-Setup.exe).
2. The app is installed into `C:\SOWBroadcast`
3. **!!Install the fonts at C:\SOWBroadcast\HTML\fonts!!**
4. Always launch the app with launch.bat

## Add OBS overlays
OBS -> Scene Collection -> Import -> C:\SOWBroadcast\SOWBROADCAST.json

## Install recomended OBS plugins 
Timer: https://obsproject.com/forum/resources/ashmanix-countdown-timer.1610/

VLC: https://www.videolan.org/vlc/download-windows.html (needeed for VLC Video Source)

TextML: https://github.com/dcmouser/obsPlugins/blob/main/jr/obs-textml.zip

## Operate
- Fill **Match** tab (teams, abbreviations, logos, colors, players, bans, maps).
- Fill **General** tab (FT, host, casters, logos, theme).
- Click **Update** to push changes.
- Use **Swap** to flip teams (includes map picks/scores).
- Use **Reset** per tab to clear inputs.

See the **GUI Reference** for field-by-field details.

# Overlays

All overlays are plain HTML/CSS/JS served by the app and updated via SSE.

## Scoreboard (`scoreboard.html`)
- Left/right team slates with logo and team names.
- Team color visible behind the logo (T1 default `#55aaff`, T2 default `#ff557f`).
- Banned hero portrait at the outer edge of each slate.
- Compact **map section** centered at the top:
  - Past maps show `{team logo} {ABBR} WIN`
  - Current map shows `{team logo} {ABBR} PICK`
  - Number of maps equals FT (1/3/5) picked in **General tab**

## Team rosters (`team1.html`, `team2.html`)
- 5v5 layout
- Players 6–8 render as smaller “Sub” cards automatically if names are set.

## Caster screens
- `singlecam.html`, `duorow.html`, `triorow.html` — clean, minimal, theme-colored edges.
- Fields: caster names can be edited in the **general tab**.

## Transition (`transition.html`)
- Full-frame splash with a slight entrance delay.  

## Replay (`replay.html`)
- Autoplays the newest file in `Scoreboard\Replay\Playlist`.
- Keep the Browser Source persistent for instant playback.

# GUI Reference

## Match tab
- **Team 1 / Team 2**
  - *Name*
  - *Abbreviation* (used in map section, e.g. `GT`, `QXO`)
  - *Score*
  - *Team Color* (default T1 `#55aaff`, T2 `#ff557f`; not swapped unless overridden manually)
  - *Load Logo…* (defaults to `Scoreboard\Temp\Team Logos`)
  - *Banned Hero* (one per team)

- **Players 1–8**
  - *Name*, *Role*, *Hero*
  - Players 6–8 are shown as “Substitutes” on roster overlays.

- **Maps**
  - Add up to FT (1/3/5).  
  - For each map: set *PICK* (by team) and *WIN* (by team).
  - The scoreboard displays pills accordingly.

- **Buttons**
  - **Update** — writes `Scoreboard\Match\*` and pushes overlays
  - **Swap** — flips teams and map picks/scores
  - **Reset** — clears only the Match tab

## General tab
- *First to* (FT1/FT2/FT3)
- *Host*, *Caster 1*, *Caster 2*
- *Broadcast Logo*, *Transition Logo* (defaults to `Scoreboard\Temp\Broadcast Logos`)
- *Color Theme* with 8 theme slots:
  - **Primary:** background behind all text areas
  - **Secondary:** color of most text
  - **Tertiary:** accents; score & “vs” backgrounds in non-ingame scenes
  - **Quaternary:** background behind non-ingame score blocks
  - **Quinary:** text for labels (“Playoffs”, brackets labels, social)
  - **Senary:** font color for messages on Away/Bracket scenes
  - **Septenary:** stinger primary background color
  - **Octonary:** stinger trailing background color
- **Update** — writes `Scoreboard\General\*`
- **Reset** — clears only the General tab

## Team Import/Export
- Export/Import per team to/from `Scoreboard\Teams\*.json`.
- Everything except **banned hero**, **color** and **score** is included.

# Replay

## Workflow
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




