# SOWBroadcast Wiki

Huge thanks to [BroadcastGG / OW_Community_Modern](https://github.com/BroadcastGG/OW_Community_Modern)!  
This project draws inspiration from their fantastic community broadcast package. Many overlay ideas, layout choices, and workflows are based on their work.

---

# Quick Start

## Install
1. Download & Run [SOWBroadcast-Setup.exe](https://github.com/AlexNB01/SOWBroadcast/releases/download/v1.0.0/SOWBroadcast-Setup.exe).
2. The app installs into `C:\SOWBroadcast`.
3. Always launch the app with **launch.bat**.

## Add OBS overlays
OBS → Scene Collection → Import → `C:\SOWBroadcast\SOWBROADCAST.json`

## Install recommended OBS plugins
- [VLC](https://www.videolan.org/vlc/download-windows.html) (needed for VLC Video Source)

## Operate
- Fill **Match tab**: teams, abbreviations, logos, colors, players, bans, maps.  
- Fill **General tab**: FT, host, casters, logos, theme, status text.  
- Fill **Draft tab**: map order, per-map results, bans, picks.  
- Fill **Waiting tab**: countdowns, waiting texts, and social links.  
- Click **Update** to push changes.  
- Use **Swap** to flip teams (includes map picks/scores).  
- Use **Reset** per tab to clear inputs.  

See the **GUI Reference** for field-by-field details.

---

# Overlays

All overlays are HTML/CSS/JS served by the app and updated via SSE.

## Scoreboard (`scoreboard.html`)
- Left/right team slates with logo, name, and team color (defaults: T1 `#55aaff`, T2 `#ff557f`).
- Banned hero portraits on slate edges.
- Compact map section at top:
  - Past maps show `{logo} {ABBR} WIN`.
  - Current map shows `{logo} {ABBR} PICK`.
  - Number of maps equals FT set in **General tab**.

## Team Rosters (`team1.html`, `team2.html`)
- 5v5 layout.
- Players 6–8 automatically appear as smaller “Subs” if names are set.

## Caster Screens
- `singlecam.html`, `duorow.html`, `triorow.html` — minimal layouts with theme-colored edges.
- Caster names are pulled from the **General tab**.

## Transition (`transition.html`)
- Full-frame splash with a short entrance delay.  

## Replay (`replay.html`)
- Autoplays newest file in `Scoreboard\Replay\Playlist`.
- Keep Browser Source always loaded for instant playback.

## Waiting Screens
- **startingsoon.html** → “Starting Soon” screen:contentReference[oaicite:0]{index=0}  
- **berightback.html** → “Be Right Back” screen:contentReference[oaicite:1]{index=1}  
- **thankyouforwatching.html** → “Thank You for Watching” end screen:contentReference[oaicite:2]{index=2}  
- Features:  
  - Left column with main text, overlay logo, and optional countdown timer.  
  - Right side video area (1420×799).  
  - Scrolling ticker below video.  
  - Optional socials bar at bottom (chips with icons + handles).

## Draft (`draft.html`)
- Scoreboard at top:contentReference[oaicite:3]{index=3}.  
- Map cards grid with picks, wins, and bans.  
- Supports:
  - Highlighted map picks (team-colored borders).
  - WIN overlays with gradients + centered logos.
  - Ban icons at corners.
  - “Pick” badges for selected maps.
  - Empty-state notes when no maps are set.

## Maps (`maps.html`)
- Full-series map overview:contentReference[oaicite:4]{index=4}.  
- Each map card:
  - Placeholder when no map is set.
  - Displays per-map score, bans, and winning team highlight.
  - Captions under maps.
  - Supports up to 7 maps.

---

# GUI Reference

## Match tab
- **Team 1 / Team 2**
  - *Name*, *Abbreviation*, *Score*, *Team Color*
  - *Load Logo…* (default path `Scoreboard\Temp\Team Logos`)
  - *Banned Hero* (one per team)

- **Players 1–8**
  - Fields: Name, Role, Hero
  - Players 6–8 shown as “Substitutes” on rosters.

- **Maps**
  - Add up to FT maps (1–7 supported).
  - Per-map fields: Name, scores, pick (T1/T2), completion status, bans (T1/T2).
  - Scoreboard and overlays update dynamically.

- **Buttons**
  - **Update** — saves `Scoreboard\Match\*` and pushes updates.
  - **Swap** — flips teams and map data.
  - **Reset** — clears only this tab.

## General tab
- *Number of Maps* (1–7).
- *Host*, *Caster 1*, *Caster 2*.
- *Status text* (shows on overlays like Maps/Draft).
- *Overlay Logo* and *Transition Logo* (default: `Scoreboard\Temp\Broadcast Logos`).
- *Color Theme* with 8 slots:
  - Primary → background behind text.
  - Secondary → main text color.
  - Tertiary → accents, “vs” backgrounds, etc.
  - Quaternary → background behind scores in non-ingame scenes.
  - Quinary → bracket/away/social label text.
  - Senary → message font color (away/bracket).
  - Septenary → stinger primary background.
  - Octonary → stinger trailing background.
- **Update** — writes `Scoreboard\General\*`.
- **Reset** — clears only this tab.

## Draft tab
- Select maps shown in draft.html

## Waiting tab
- *Videos Directory* — folder with looping videos.  
- *Countdown Timer* — set duration (in seconds).  
- *Texts*:  
  - **Starting Soon**  
  - **Be Right Back**  
  - **Thank You for Watching**  
- *Socials* — add Twitter, Twitch, YouTube, etc. (shown as chips in overlays).  
- *Timer Control* — start/stop countdown.  
- **Update** — saves waiting screen data.  
- **Reset** — clears waiting tab fields.

## Team Import/Export
- Per-team export/import: `Scoreboard\Teams\*.json`.
- Excludes banned hero, color, and score.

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




