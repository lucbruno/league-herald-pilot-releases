<div align="center">
<img src="docs/views/icon.png" width="112" height="112" alt="League Herald Pilot icon">

# League Herald Pilot

A League of Legends desktop companion for Windows: it runs your champion select, calls the game out loud, adds a few in-game helpers and records your games.

[![Download](https://img.shields.io/badge/Download-Windows%20installer-c8aa6e?style=for-the-badge&labelColor=010a13)](https://github.com/lucbruno/league-herald-pilot-releases/releases/latest/download/League-Herald-Pilot-Setup.exe)
[![Guide](https://img.shields.io/badge/Guide-how%20to%20use-0ac8b9?style=for-the-badge&labelColor=010a13)](#use)
[![Français](https://img.shields.io/badge/Version-fran%C3%A7aise-a09b8c?style=for-the-badge&labelColor=010a13)](README.md)

</div>

---

What it does, in six tabs:

- **Pick & Ban**: auto-accept, a pick list and a ban list for each role, summoner spells for each pick, the matching rune page, matchup tips.
- **Voice assistance**: a voice reads out game start, minion spawns and every epic objective before it spawns. You can use your own sounds.
- **Live**: gold differences on the Tab scoreboard, an enemy summoner-spell tracker, and inhibitor and buff timers.
- **Stats**: a table of the 10 players (rank, winrate, recent games) on a hotkey, a post-game report, and your game history.
- **Recording**: records every game automatically, with chapters at your kills, deaths and objectives.
- **Settings**: language, startup, Riot API key, account, export and import.

<img src="docs/views/en/pickban.png" width="560" alt="Pick & Ban tab: per-role pick and ban lists with summoner spells, and the automation settings">

Everything runs on your PC. The app talks only to Riot's official local APIs: the League client (LCU) for champion select, and the read-only Live Client Data API for the game clock. It does not read game memory or inject anything. The in-game helpers are ordinary transparent windows drawn over the game.

## Install

1. Download **[League-Herald-Pilot-Setup.exe](https://github.com/lucbruno/league-herald-pilot-releases/releases/latest/download/League-Herald-Pilot-Setup.exe)** and run it.
2. The installer is not signed, so Windows SmartScreen shows "Windows protected your PC". Click **More info → Run anyway**.
3. Optional, for voice announcements in French: install the Windows French voice (Settings → Time & language → Language & region → Add French, with **Text-to-speech** checked).

The app updates itself when a new version is published here. To uninstall it, use Windows' **Apps → Installed apps**.

## Use

Start the app, then the League client. By default, the window docks to the right of the client and follows it when you minimize or restore it.

Everything is off by default except the voice announcements. Turn on what you want in each tab. A change is saved right away.

**Title bar buttons:**

| Button | What it does |
|---|---|
| **Stats** | Opens or closes the report of your last game (out of game only). |
| **My history** | Opens your game history in the stats window. |
| **Replay** | Opens the last recorded video. |
| **op.gg** | Opens your live game's op.gg page in the browser. No API key needed. |
| **Bell** | Recent problems, for example a rune page that failed to import. |
| **Collapse** | Switches to the mini widget (see below). |

**Display mode:** the in-game helpers (Tab scoreboard, spell tracker, timers, stats panel) appear only in **Borderless** or **Windowed** mode. In exclusive **Fullscreen**, the game covers them. Voice and recording work in every mode.

### Mini widget

<img src="docs/views/en/mini.png" width="320" alt="Mini widget: status, role, pick and ban during champion select">

The collapse button in the title bar shrinks the app to a small widget. It shows the status (waiting, queue popped, champion select, in game), your role, pick and ban, the session's LP, and the **Stats** and **Replay** buttons. Settings are changed in the full window. Each mode remembers its own window size.

### Champion select: Pick & Ban tab

#### Pick and ban lists

For each role (Top, Jungle, Mid, ADC, Support) you have a **Picks** list and a **Bans** list, in order of priority. Type a name in **Add a champion…** to add one. Drag and drop to reorder, and click the ✕ to remove one. If your first choice is banned or taken, the app moves on to the next one.

Each pick has two slots, **D** and **F**, for its summoner spells. They are applied once, when that champion is selected, and you can still change them in the client afterwards. An empty slot leaves your spells as they are. If you choose the spell already in the other slot, the two swap.

The tabs above the lists are **Global**, **Solo/Duo**, **Flex** and **Normal Draft**. In a queue that has a tab, its lists are tried first. When they are empty, or all their champions are taken or banned, the **Global** lists take over.

Automation works in Solo/Duo, Flex, Normal Draft and custom games. It is not active in League Classic lobbies, whose champions use a different roster.

#### Automations

| Option | Default | What it does |
|---|---|---|
| Auto-accept the queue | Off | Accepts the "Match found" pop-up. |
| Auto-accept pick-order swap requests | Off | Accepts requests to swap pick order (1st pick, 2nd pick…). Lane swaps and champion trades are never answered automatically. |
| Select my rune page from champion + role | Off | Once your champion is locked, activates your existing page whose name contains the role and the champion (see below). |
| ↳ No matching page: create the page Riot recommends | Off | If no page matches, creates Riot's recommended page, named ROLE + CHAMPION. Fails if all your page slots are full. |
| ↳↳ Use the OP.GG meta page instead of Riot's | Off | The created page comes from OP.GG. If OP.GG is not available, Riot's page is used. |
| Propose the meta rune page (OP.GG) after lock-in | Off | Shows OP.GG's page with its win rate and an **Import rune page** button. |
| Reference rank (OP.GG) | Diamond+ | The rank whose OP.GG statistics are used. |
| Pre-pick delay | 0 s | Waits this long after champion select opens before hovering your pick. |
| Lock the pick at | 5 s left | Locks your pick when this much time is left. The app never locks with less than 3 s left. |
| Accept the queue at | 5 s left | When to accept the ready check. |
| Ban at | 5 s left | When to lock the ban. |

**Rune page naming.** The app looks for a page whose name contains the role and the champion, for example "MID VELKOZ" or "Support Vel'Koz". Recognized role words: mid, jgl or jungle, bot or adc, supp or support, top. Case, accents and apostrophes are ignored. If only one page mentions the champion, it is chosen even without a role in its name. The page is applied once, so a page you select by hand afterwards stays selected.

#### Matchup tips

<img src="docs/views/en/tips.png" alt="Matchup tips: your lane, the enemy jungler and the objectives during champion select">

When **Matchup tips** is on (in the **Stats** tab), a card above the lists shows your lane matchup, the enemy jungler, your jungler and the objectives. Each part is prepared once its champions are locked, never on a hover. When the game starts, the real roles correct the guessed ones. The same tips appear in the mini widget and in the hotkey panel in game. Your own stats come from your history on this PC. Summoner's Rift only.

### Voice assistance tab

<img src="docs/views/en/voice.png" width="560" alt="Voice assistance tab: volume, custom announcements and objectives">

| Option | Default | What it does |
|---|---|---|
| Enable voice announcements | On | Turns every announcement on or off. |
| Volume | 50 % | 50 % is your normal system volume. Above 50 %, the voice is amplified up to 10 times, so you can hear it over the game. **Test** plays a sample. |
| Announce game start | On | Speaks when the game starts. |
| Announce at | 5 s | Game time of the game start announcement. |
| Custom announcements | 3 lines | Any line you want, spoken at a game time in seconds. Minion lines come preset: 0:20, 0:30 and 0:55. **+ announcement** adds one, ✕ removes one. |
| Announce objectives | Off | Announces scuttle, void grubs, dragon, herald and Baron (Nashor). Each can be turned off. |
| Announce before the objective | 45 s | How long before the spawn the announcement plays. |

**Your own sounds.** Every announcement has a ♫ spot. Drop an audio file on it (wav, mp3, ogg…) to replace the Windows voice for that line. Click ✕ on the file to go back to the voice.

**Advanced: spawn times.** For each objective you can change the first spawn and the respawn time, in game seconds. Dragon and Baron are announced again after each kill, using the game's events. A respawn of 0 means the first spawn only. Once a team has the dragon soul, the Elder dragon automatically uses 6 minutes. If a patch changes the timers, change them here.

| Objective | First spawn | Respawn |
|---|---|---|
| Scuttle | 2:55 | none |
| Void grubs | 8:00 | none |
| Dragon | 5:00 | 5:00 |
| Herald | 15:00 | none |
| Baron | 20:00 | 6:00 |

### In game: Live tab

<img src="docs/views/en/live.png" width="560" alt="Live tab: session, gold diffs, enemy spell tracker and respawn timers">

The **Session** block at the top shows the client status and your Solo/Duo session: LP per game, streak, trend, LP to the next division, season winrate and the session's peak. The **op.gg** and **Show last game stats** buttons are also here.

#### Gold differences on the Tab scoreboard

<img src="docs/views/game/tab.png" alt="Tab scoreboard in game: gold difference on each row and the team total on top, enemy spell cooldowns (250, 251) on the scoreboard icons">

While you hold **Tab**, the app writes the gold difference of each lane in the middle of the scoreboard: green when your side is ahead, red when the enemy is. The difference is the shop value of the items each player holds, without used consumables or unspent gold.

| Option | Default | What it does |
|---|---|---|
| Show gold diffs while Tab is held | Off | Turns the feature on. |
| Per lane | On | One difference for each row of the scoreboard. |
| Team diff | On | The total difference, above the first row. |
| First scoreboard row (% height) | 29.5 | Advanced. Vertical position of the first row. |
| Row spacing (% height) | 6.9 | Advanced. Distance between two rows. |
| Team diff: horizontal / vertical position (%) | 50 / 22.5 | Advanced. Where the team total sits. |
| Calibration mode | Off | Advanced. Keeps the overlay visible with guide lines, without holding Tab, so you can adjust the numbers above. |

The default positions were measured at 1920×1080. At another resolution or HUD size, turn on calibration mode in a practice game and adjust the two % values until the numbers sit on the rows.

#### Enemy summoner spells

<img src="docs/views/game/widget.png" width="405" alt="Enemy-spell widget: the 5 enemies with their summoner spells and running cooldowns">

A small widget lists the 5 enemies and their summoner spells.

- **Left-click** a spell: starts its real cooldown.
- **Double-click** while it runs: removes 5 seconds.
- **Right-click**: resets it.

The cooldown takes summoner spell haste into account. Lucidity boots are read from the enemy's items when you click. Cosmic Insight is read through your Riot API key when one is set. Otherwise the app assumes it when the enemy runs the Inspiration tree, and the dot on their icon corrects it in one click. Drag the widget by its header, resize it from the corner, and lock it with the padlock.

| Option | Default | What it does |
|---|---|---|
| Show the enemy-spell widget in game | Off | Turns the widget on. |
| Start the countdown with N seconds already elapsed | 0 s | Covers your reaction time between the spell and your click. |
| Show when enemy Flashes are back | Off | A line under the widget, for example "TOP 6:30, MID 10:20", in game time, to type in chat. |
| Show the widget only while Tab is held | Off | Hides the widget until you hold Tab. Unlocked, it stays visible so you can move it. |
| Mirror countdowns on the Tab scoreboard | On | Running timers also appear on top of the real spell icons of the scoreboard. Clicking a spell there starts it too. |
| Widget background transparency | 10 % | 100 % shows the icons only. |
| Tab countdowns: positions | calibrated at 1080p | Advanced. Horizontal position for blue side and for red side, first row, row spacing, and the gap between the two spells. |
| Sync enemy cooldowns with teammates | Off | Teammates who run the app in the same game see the timers you start, and you see theirs. Pairing is automatic. Only the timers are sent; off means nothing is sent. |

#### Respawn timers

<img src="docs/views/en/respawn.png" width="300" alt="Respawn timer widget: inhibitor and buff countdowns">

| Option | Default | What it does |
|---|---|---|
| Show a timer widget | Off | When an inhibitor or a nexus turret falls, or a team takes Baron or the Elder dragon, a countdown appears: inhibitor 5:00, nexus turret 3:00, Baron buff 3:00, Elder buff 2:30. Green is your side, red is the enemy. |
| Widget background transparency | 10 % | Advanced. 100 % shows the timers only. |

### Stats tab

<img src="docs/views/en/stats.png" width="560" alt="Stats tab: player history, post-game report, matchup tips, scouting and panel look">

The scouting table and the post-game report need a **Riot API key**. It is free; see [Settings](#settings).

#### Player history

Your recorded games show first. Search for a player you met in a recorded game, then open one of their games in the stats window from their point of view. **This season with you** shows your record with and against that player since January 1. Nothing is requested again from Riot: only games already on your PC are used.

#### Post-game report

<img src="docs/views/en/postgame.png" alt="Post-game report: scoreboard, damage, gold lead chart and item timeline">

About 1 to 2 minutes after the game ends, Riot publishes its statistics. The report then shows kill participation, damage breakdown, vision, the gold lead over time, each player's item timeline and short tags. Open it with the **Stats** button.

| Option | Default | What it does |
|---|---|---|
| Analyze the last game | Off | Fetches and keeps the report of your last game. |
| Open the report automatically when the game ends | Off | Never opens during champion select or a game. |
| Name the best and worst player of the game | Off | A joke label for the best and worst rated player. |
| Show every player's rating | Off | A role-relative rating on each row: 100 is an average game. |
| Teams in the post-game report | Classic | Classic (same direction), mirrored with champions on the edges, or mirrored with champions in the center. |

#### Matchup tips

| Option | Default | What it does |
|---|---|---|
| Matchup tips | Off | Your lane, the enemy jungler and the objectives, in champion select and in the hotkey panel. |
| Use the server | Off | Adds Master+ data: matchups, builds, suggested picks and bans for your role. Needs a signed-in account. Only champions, roles, queue and language are sent, never your Riot ID. |
| My stats: ranked games only | Off | Your own numbers count ranked games only. |

#### In game: player table (scouting)

<img src="docs/views/game/scout.png" alt="Player table in game: rank, winrate, recent games and badges for the 10 players">

At game start, the app looks up the 10 players: rank, winrate, recent games, and badges such as SMURF, win or loss streak, AUTOFILL (off their main role) and their record on the current champion. It also shows whether you have played with or against each player recently. With a personal key, the table fills in 1 to 2 minutes: ranks first, then recent games.

| Option | Default | What it does |
|---|---|---|
| Scout the 10 players at game start | Off | Turns scouting on. |
| In-game hotkey: show/hide the stats panel | Off | Lets you open the table in game. |
| Panel hotkey | Ctrl+X | Click the field and press a key combination. The hotkey works only in game. |
| Champions in the panel | On the edges | On the edges like Tab, or in the center with the stats outward. |
| No valid key: open op.gg automatically at game start | Off | A fallback when no Riot key is set. |
| Show player ranks on the Tab scoreboard | Off | A rank badge next to each name on Tab. Its two horizontal positions are under Advanced. |

#### Stats panel look

| Option | Default | What it does |
|---|---|---|
| Open the stats panel on the second monitor | Off | In game, it opens on the monitor that does not show the game. |
| Stats panel theme | Dark | Dark or light. |
| Stats panel opacity | 90 % | Lower shows more of the game behind it. |

You can move the panel by its header and resize it from its corner; it remembers its size and position. **Esc** closes it.

### Recording tab

<img src="docs/views/en/recording.png" width="560" alt="Recording tab: folder, retention, microphone, chapters and quality">

When it is on, every game is recorded from the loading screen to the end: the game's monitor, your PC audio (game, Discord…) and your microphone. The events you check become chapters inside the video file; you can jump to them in VLC. The file name is "player - champion VS opponent".

| Option | Default | What it does |
|---|---|---|
| Automatically record every game | Off | Turns recording on. |
| Videos folder | Videos\League Herald Pilot | **Choose…** changes it, **Open folder** opens it. |
| Maximum videos kept | 20 | The oldest videos are deleted beyond this number. 0 keeps them all. |
| Also record my microphone | On | Adds your mic. |
| Monitor to record | Auto | Auto picks the monitor with the game window. |
| Chapters | all on | My kills, my deaths, my assists, objectives (dragon, Baron, herald, grubs), turrets, inhibitors, multikills and aces. |
| Place chapters N seconds before the event | 0 s | Jumping to a chapter then lands just before the action. Maximum 60 s. |
| PC audio source | Default output | **Default output** follows Windows' default device. Choosing a specific device records that device directly, as a separate track aligned to the video. |
| Microphone to record | Default device | Choose a microphone. **Refresh devices** reloads the lists. |
| Recorded microphone volume | 100 % | Mic level in the mix, up to 1000 %. Very high values can clip. |
| Frames per second | 60 | Advanced. 30 or 60. |
| Resolution | 1080p | Advanced. Native, 1080p or 720p. |
| Video bitrate at 1080p30 | 8 Mbps | Advanced. Scaled to the real resolution and frame rate: 8 Mbps becomes about 16 Mbps at 1080p60. |
| Start N seconds after the game window appears | 5 s | Advanced. Skips the desktop at the start. |
| Recorded PC-audio volume | 100 % | Advanced, specific device only. A specific device is captured after the Windows volume, which is often low. |
| PC-audio / video offset | 0 ms | Advanced, specific device only. Positive delays the audio, negative brings it earlier. |

The video has a **Mix** track (PC audio plus mic), and also the raw **System** and **Mic** tracks for editing. **Test clip (10 s)** records 10 seconds of your desktop to check your settings. **Open last video** opens the latest file.

### Settings

<img src="docs/views/en/settings.png" width="560" alt="Settings tab: language, startup, Riot API key, account and export">

| Option | Default | What it does |
|---|---|---|
| Language | Français | French or English, for the whole app and the voice. |
| Dock the window to the right of the League client | On | Also follows minimize and restore. |
| Start with Windows | Off | The app runs in the background and its window opens and closes with the League client. |
| Mini widget mode | Off | Same as the collapse button in the title bar. |
| Riot API key | empty | Needed for scouting and the post-game report. **Test key** checks it. Stored on this PC only. |
| Account | signed out | Optional and invite-only: keeps your game history and settings on the server, so a new PC gets them back. Signed out, everything stays on this PC. |
| Sync my Riot key with my account | Off | Stores the key encrypted on the server, for your other PCs. |
| Export… / Import… | | One file with all your settings and custom sounds, to move them to another PC. It contains your Riot key, so do not share it. On import, this PC's recording folder, monitor, mic and audio source are kept. |
| Check for updates | | Updates install automatically; this button checks now. |

**Get a Riot API key.** Go to [developer.riotgames.com](https://developer.riotgames.com) and sign in with your Riot account. The dashboard gives a **Development API Key** that expires every 24 hours. For a key that does not expire, choose **Register Product → Personal API Key**. Paste the key in Settings and click **Test key**.

## Troubleshooting

| Problem | Fix |
|---|---|
| The overlays do not show in game | Set the game to **Borderless** or **Windowed**. Exclusive Fullscreen hides them. |
| Gold diffs or spell timers are not on the scoreboard rows | Use calibration mode (Live tab → Positioning) and adjust the % values for your resolution. |
| The voice is in English while the app is in French | Install the Windows French voice (see [Install](#install)). |
| The scouting table stays empty | Check the key with **Test key**. A development key expires after 24 hours. |
| The rune page is not selected | Rename the page with the role and the champion, for example "MID AHRI". |

*This repository contains only the published versions; the source code is private. League Herald Pilot is not endorsed by Riot Games and does not reflect the views of Riot Games or anyone officially involved in producing or managing League of Legends.*
