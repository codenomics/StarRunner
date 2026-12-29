# StarRunner

All your Star Citizen tools in one window. StarRunner puts player lookups, mining scans, hauling routes, your inventory, blueprints, language packs, notes and a ship radio side by side in tabs, so you can keep one app open next to the game instead of a pile of websites and spreadsheets.

StarRunner is an unofficial fan-made tool. It is not made, endorsed or supported by Roberts Space Industries or Cloud Imperium Games.

### Features

- Hauling: type in your cargo contracts and get the best order to pick up and drop off, with gateway jumps and big contracts split into trips that fit your ship. Save routes and contracts, check off stops with a key while you play (F8), and keep a small on-top window with your next stop.
- Cargo map (optional): see where every box sits in your ship's hold at each stop, and move or stack them yourself.
- Mining: reads the scan number off your screen and shows which rock it is in a small see-through overlay. A key of your choice shows or hides it.
- Refinery timers (on the right of the Mining tab): press a key at the refinery terminal and it reads the station and the time left off the screen and starts a timer, with a sound when the order is done. You can also add timers by hand.
- Inventory: keeps track of what you have stored where, across the universe, and knows where you last opened your inventory in game.
- Blueprints: adds the blueprints you receive in game by itself and shows what each one takes to craft.
- Wikelo: lists what Wikelo trades for right now, with the items each offer needs, and shows which ones you can do from what is in your Inventory.
- Citizens: look up any player by their handle and see their public RSI profile, organizations and rank.
- Language Packs: edit the game's language file and put your edits back after every patch.
- Notes: a light notepad that saves by itself.
- HCN Radio: plays HCN Radio's fan-made Star Citizen stations, with ship radio sound effects and a small on-top player.
- Live game data (Star Citizen 5.0 and later): with the game's own Game Telemetry turned on, StarRunner sees your wallet balance, where you are, your last ship and when you die, as it happens. The Wallet tab lists every change to your balance. Hauling uses it too: it switches to the ship you sit in, reminds you to read a contract you track, and tells you when you reach your next stop (pop-up over the game, mini window highlight, sound - each can be turned off in Settings &gt; Hauling alerts...). It can also warn you about low fuel, low oxygen, being targeted and missile locks.
- Home: RSI server status, your play time, and looks from the ship makers' cockpit screens (Aegis, Drake, Origin, RSI and more).
- Turn off the tabs you don't use, and it keeps itself up to date.

> This application is built by AI. I made this for myself and I'm uploading it to GitHub for backup and to share in case anyone can get any use out of it. It's pretty specific to my setup and my needs, but if you can get any use out of it, then enjoy.
>
> Use at your own risk. I offer no warranty or guarantees for this software.

## Download

**Latest version: v5.0** (Dec 29, 2026)

- [StarRunner_v5.0_no-install.zip](https://github.com/codenomics/StarRunner/releases/download/v5.0/StarRunner_v5.0_no-install.zip) - 15 MB
- [StarRunner_v5.0_Setup.exe](https://github.com/codenomics/StarRunner/releases/download/v5.0/StarRunner_v5.0_Setup.exe) - 15 MB
- [StarRunner_v5.0_source.zip](https://github.com/codenomics/StarRunner/releases/download/v5.0/StarRunner_v5.0_source.zip) - 610 KB

What's new in v5.0:

- Live game data now uses Star Citizen 5.0's official Game Telemetry: click Set up live game data on the Home tab, turn it on in the game (or let StarRunner do it) and paste the game's passphrase
- Home shows where you are, your current or last ship, and deaths this session with a likely cause (ship crash, combat, no oxygen, instant...)
- The old 4.10 live data switch is gone
- Added a note that StarRunner is an unofficial fan tool, and the Star Citizen Developer Terms file
- The refinery reader no longer keeps a growing debug file
- Hauling: reads 5.0 contracts with the Read screen key (new objective wording, short names like "NB Int. Spaceport")
- Hauling: sit in a pilot seat and the route and cargo map switch to that ship
- Hauling: "Where I am in game" as the start follows you as you move
- Hauling: tracking a contract that isn't on your list reminds you to read it, and the same contract is never added twice
- Hauling: arriving at your next stop shows a pop-up over the game, a highlight in the mini window and a sound (each can be turned off in Settings > Hauling alerts...)
- Hauling: Auto check-off now finishes whole contracts (complete, abandoned or failed come off the list, with their stops); stops and trips are checked off with your key. "Ask me first" lets your check-off key confirm a finished contract
- Wallet: contract pay shows the contract's name, and new purchases show "Checking the game's logs" while the logs catch up
- Live game data: a wrong passphrase is only tried once, then a pop-up tells you to paste the right one
- Mining: ore finder numbers updated for patch 5.0, and a key to show or hide the mining overlay
- Alerts over the game: low fuel, low quantum fuel, oxygen dropping, being targeted and missile lock, with sound (each can be turned off in Settings > Alerts and pop-ups...)
- All pop-ups share one look (the mining overlay's, or your own) and show on the right side of the screen by default, or drag them to any spot you like; they wait until a quantum jump ends
- Hauling: the mini window opens when you sit in a pilot seat with a route planned
- Wallet: each change notes where you were and your ship, refuel, repairs, restock and insurance claims are named, short contract pay shows "Paid X of Y (short)", and Place names... merges places written two ways
- My ships: give your ship a name and model ("Fat Bee" is an RSI Hermes); StarRunner uses your name when you sit in one, and it gets that model's cargo grid
- Hauling: the RSI Aurora Mk II is on the ship list, and a ship that isn't on the list says so
- Settings button at the top right: Check for updates, Themes, game alerts, Two PCs, and which tabs show
- Each mini window (hauling, waypoints, radio) has its own transparency slider, on its own tab
- Home is tidier: just the info cards (live game data, Game data, RSI status, play time), and the What's new window scrolls
- Waypoints tab: type /showlocation in game chat to save a spot (with the place and your ship), then Find it to see how far away it is and which way to turn, in a pop-up over the game or a Mini window with a big arrow you can make any size (in a ship or on a bike the arrow turns with you and the distance counts down). In Stanton it also says the closest place to quantum travel to, with the heading and distance from there. Works on and in orbit around the planets and moons of Stanton and Pyro, and Nyx I (not at stations or in open space)
- Dashboard (button at the top of the window): a separate window for a second screen, with pages of live widgets you move and resize on a grid: status strip, your body with injuries, lungs and helmet, vitals, loadout with warnings, ship and fuel, flight, shields and hull, warning lights, where you are, waypoint arrow, tracked contract, hauling route, refinery timers, wallet, this session, performance, HCN Radio and a clock. It shows a picture of your ship, like a hologram in your theme's color (nearly every ship in the game), and you can add your own (Widgets menu)
- StarRunner notices a new Star Citizen patch and gets the newest recipes, Wikelo offers, hauling distances, prices and ship parts by itself (button and switch in Settings)
- Mining: Can I break it? Pick your ship, laser, modules and gadget, scan a rock and press your Read screen key (or type its numbers): it says if you can break it, how much power it takes and what would help
- Dashboard: Signature scanner and Can I break it? widgets, and a Mining page (Widgets > Add the Mining page)
- Two PCs: play on one PC and keep StarRunner and its dashboard on another (Settings > Two PCs). The gaming PC runs a small helper that reads the screen, sends your keys and /showlocation, runs the mining overlay and shows pop-ups and the hauling and waypoint mini windows over the game. Everything is set up from the dashboard PC, also the mining scan area and overlay; Language Packs stay on the gaming PC. The PCs pair with a code and talk encrypted, only inside your home network
- The What's new window is grouped by tab, with headings
- Language Packs: a new layout that matches the rest of StarRunner
- Language Packs: pick the game version (LIVE, PTU, HOTFIX...) from a dropdown. Opening, saving and backups all use it, and the save button names it
- Dashboard: the Ship widget shows landing gear, doors and SCM/NAV, and there is a small widget with just those
- Dashboard: Warning lights now looks and lights up like the strips beside your ship's screens, and a new Ship systems widget shows what's running (engines, life support, sensors, lights, doors and more)

Older versions are on the [Releases page](https://github.com/codenomics/StarRunner/releases).

## Getting started

### Installer (recommended)

1. Download the file ending in `_Setup.exe` above.
2. Double-click it and click Install. It installs just for you - no admin password needed - and adds Start menu and Desktop shortcuts.
3. To remove it later: Windows Settings > Apps, find StarRunner and click Uninstall.

### No install (portable zip)

1. Download the file ending in `_no-install.zip` above.
2. Right-click it > Extract All, and pick a folder. Don't run it from inside the zip.
3. Open the folder and double-click the app's .exe. Nothing is installed; delete the folder to remove it.

Windows says "Windows protected your PC"? Click More info > Run anyway. It shows that for apps without a paid signing certificate.

## Source code

Want to see how it works, or build it yourself? Download the file ending in `_source.zip` above, extract it and double-click `Build.bat`. It only uses the C# compiler that already comes with Windows, so there is nothing to install.

## More details

```
GETTING STARTED
---------------
Pick one. Both give you the same app.

OPTION 1 - INSTALLER (recommended)
  Download the file ending in _Setup.exe, double-click it and click Install.
  It installs just for you (no admin password) and adds Start menu and
  Desktop shortcuts. Needs Windows 10 or 11 (64-bit).
  To remove it later: Windows Settings > Apps > StarRunner > Uninstall.

OPTION 2 - NO INSTALL (zip)
  1. Download the file ending in _no-install.zip. Right-click it -> Extract
  All... and put the StarRunner folder somewhere it can stay (for example
  Documents). Don't run it from inside the zip.
  2. Double-click StarRunner.exe. Nothing is installed; to remove it, delete
  the folder.

"Windows protected your PC"? Click "More info" -> "Run anyway".
Windows shows that for apps downloaded from the internet that aren't
signed with a paid certificate.

LIVE GAME DATA (optional)
  On the Home tab click "Set up live game data..." and follow the two steps:
  1. In the game: Options > Comms, FOIP, VR & Head Tracking > Game Telemetry:
     Yes (leave Local Services Access on Local Only). Or click "Turn it on
     for me..." and StarRunner adds the setting to the game's user.cfg for you.
  2. Copy the Game Telemetry Passphrase from the same page in the game and
     paste it into StarRunner. Restart the game if it was running.

TWO PCs (optional)
  Play on one PC and keep StarRunner and its dashboard on another. Both PCs
  run StarRunner and are on the same home network. Start with the gaming PC:
  1. Gaming PC: Settings > Two PCs... > This is the gaming PC. Click "Open the
     firewall..." and say yes to Windows, then Save. StarRunner becomes a small
     helper there and shows an address and a pairing code.
  2. In the game's options (Comms, FOIP, VR & Head Tracking): Game Telemetry
     Yes, and Local Services Access on External instead of Local Only.
  3. Dashboard PC: Settings > Two PCs... > This is the dashboard PC. Type the
     address and the code, click "Live game data..." and paste the game's
     passphrase, then Save.
  Not connecting? Windows has to have the gaming PC's network set to Private
  (Windows Settings > Network & internet > your connection).
  Only do this on a home network you trust: the game doesn't encrypt its live
  data, so someone on the same network could read it and your passphrase.
  After that everything is set up from the dashboard PC, also picking the
  mining scan area and placing its overlay (on a picture of the gaming PC's
  screen). Only Language Packs stay on the gaming PC, next to the game.
  To stop: pick "One PC" on both, and "Close it again..." for the firewall.

USING IT
--------
- Click a tab at the top to switch tools. StarRunner remembers the tab you
  had open. Drag a tab sideways to put the tabs in your own order. The window
  can be resized and maximized.
- Home tab: a quick look at each tool and the look in use, the RSI server
  status (checked every 10 minutes; "Status page" opens the full page) and
  your play time: the total since your earliest game log entry, this week and today.
  It keeps counting after patches, even once the game deletes old logs.
  If the game is installed somewhere unusual (another drive, say) and no play
  time shows, click Find my game folder on that card and pick your StarCitizen
  folder (the one with LIVE inside). The other tabs that read the game folder
  use it too.
  Tabs you don't use can be hidden with the Hide button next to each tool
  (nothing in them is deleted); Show brings one back.
- Game data backup (Home tab): copy your keybinds, custom characters and game
  settings from one game version to another (for example LIVE into a new PTU or
  HOTFIX), keep a dated zip backup in a folder you choose, and put a backup
  back later. The game must be closed to copy or restore. Before anything is
  replaced, what was there is saved in a "before changes" folder next to your
  backups. Only your own user files are touched, never the game itself.
- Themes (Themes... on the Home tab): previews of every
  look - Runner, plus looks from the ship makers' cockpit screens (Aegis,
  Aopoa, Argo, Banu Souli, Crusader, Drake, Esperia, Gatac, Grey's Market,
  Kruger, MISC, Origin, RSI). Pick one and click Restart now to use it.
- Citizens tab: type a player's handle (the name in the address of their
  RSI profile) and press Enter or click Look up.
  Click any name in the Recent list to look that player up again. Their
  organizations are listed with the player's rank in each; click one to see
  its Overview, History, Manifesto, Charter and a Members list. "Open on
  RSI website" opens their page in your browser.
- Mining tab:
  1. Click Pick area, switch to the game and scan a rock so the number shows.
     After 5 seconds the screen freezes - drag a box around the number.
     (Any game window mode works: Borderless, Windowed or Fullscreen.)
  2. Click Start reading. The overlay shows e.g. "3x Titanium" while the
     number is on screen. It keeps working while you use the other tabs.
  The Signatures button opens the table of scan numbers (you can fix or add
  values after game updates). Overlay settings opens a window for the
  overlay's colors, size, how long it stays and where it sits. Press F1 for
  more help.
- Language Packs tab:
  1. Click Choose language file (or drag a global.ini onto the window). "Get
     newest" downloads a community language pack from GitHub.
  2. Search the list, click an entry and type in the Current value box.
  3. Save my changes keeps just your edits in a small file (Documents\LangRunner).
     When a new version of the file comes out, open it and click Load my
     changes to put your edits back on it.
  4. Pick the game version (LIVE, PTU, HOTFIX...) next to the save button.
     Saving puts the file into that version and backs up the old one.
     Windows may ask for permission to write there - click Yes. Backups...
     lists the backups so you can put one back. Press F1 for the guide.
- Notes tab: click New note and type. The first line is the title. Notes save
  by themselves and are plain text files in Documents\StarRunner Notes.
- Inventory tab:
  1. Open your inventory in game at a station or city, then click Add item.
     StarRunner picks that place for you (it reads the game's log file). Pick
     the type, type the name and the amount (units, SCU or cSCU) and click
     Add, or Add + next to keep going. With SCU you can also type how many
     cargo boxes and their size (for example 8 x 8 SCU) and it works out the total.
  2. Your places are listed on the left by system and planet. Click one to
     see what's there. All items adds up the same things across every place and is
     read only (double-click a row to jump to where it is).
  3. The search box looks through every place at once. Double-click a result
     to go there.
  4. Each item has small buttons: -1 and +1 to change the amount quickly,
     then edit, move (all of it or part of a stack) and remove.
     Right-click a place to rename it, make it your home, or remove it.
  5. Tools: Set home location, Move everything home (after a patch moves your
     stuff), Back up / Load a backup, Match names to Wikelo and blueprints,
     Item colors and Clear all.
  6. Typing a name suggests the names Wikelo and the blueprints use. "Match
     names to Wikelo and blueprints" renames items you already have to those
     exact spellings (it shows you the list first). It also notices names that
     look cut off or misspelled (like "Wikelo Favo" or "Wekelo Favor") and asks,
     one at a time, whether to change them or leave them as they are.


- Hauling tab:
  1. At the top left, pick your ship (or type its cargo SCU), where you
     start, and Shortest distance or Fewest stops.
  2. Click Add contract for each hauling job: where it's picked up, where it
     goes, how many SCU (and the reward if you like). If a contract has
     more than one pick-up or drop-off, click "+ Add a pick-up or drop-off"
     and add a line for each, with its own SCU. Each contract has
     buttons to edit or remove it. Clear contracts empties the whole list
     (it asks first).
  3. The best order shows in the middle: each stop with what to load and
     unload, the distance flown and any gateway jumps. Check stops off as you
     fly them. Big contracts are split into trips that fit your ship.
     Checked stops stay as they are: add or remove a contract on the way
     and only the rest of the route is worked out again, from your last
     checked stop. A contract in a checked stop can't be edited.
     Under the contracts you see the total pay (from the rewards you typed)
     and how much you have earned so far.
  4. Ship list: type part of a name to find it. My ships... adds your own.
  5. Saved routes... keeps a whole route (ship, start and contracts) to load
     again later. The disk button on a contract saves just that one, and
     Saved contracts... adds it back to the list.
     Check-off key: press F8 while you play to check off the stop you're at
     (click "Check-off key: F8" to pick another key or turn it off).
  6. Cargo map (optional): check "Show the cargo map" and pick your ship. About
     100 ships already have their cargo holds filled in (with the biggest box each
     hold takes). If yours doesn't, or you want to add the ramp side, click
     Edit grid to draw its cargo hold once (squares across, long and high, and
     the ramp edge). In each contract you can type the boxes the freight
     elevator lists, or click the boxes button on a contract to set them
     later. The map shows in its own column on the right. Click a stop to see
     where every box sits: Arrive shows
     what to take off, Leave shows what was put on. Drag a box to move it
     (drop it on another box to stack it, or on an empty spot to put it on
     the floor), right-click to turn it. You usually only see the box sizes at the
     freight elevator: click the boxes button on that stop in the route and
     type them there.
  7. Mini window (top right): a small window with just the stop you're
     flying to. The check button next to the place checks it off (in the
     route too) and shows the next stop; the curved arrow at the top
     undoes the last one. The size button switches between wide, tall
     (also shows the next stops) and a one-line strip; drag the bottom-right
     corner to make it bigger or smaller. It stays on top of other windows; for
     it to show over Star Citizen, run the game in Borderless mode.
- Refinery timers (right side of the Mining tab):
  1. Start a refinery work order in the game. On the terminal's PROCESSING
     screen (the one that says TIME REMAINING), press the refinery key
     (F9 to start with; the Key button changes it). StarRunner reads the
     station, the work order, the materials and the time left, and starts a
     timer. The key works while the game is in front, so run the game in
     Borderless or Windowed mode.
  2. No key handy? Click Read the screen, switch to the game, and it reads
     the screen five seconds later.
  3. Press the key again on the same order to correct the time. Timers
     for different stations or work orders run side by side.
  4. Add by hand starts a timer from text like: Seraphim Station, 1h 30m.
     The x on a timer removes it; Clear finished removes all done ones.
  5. A sound plays when a timer finishes. Timers are kept when you close
     StarRunner, but you only get the sound while it is open.
- Blueprints tab:
  1. Blueprints you receive in game are added by themselves (StarRunner
     reads them from the game's log files, including older ones). Opening
     the crafter doesn't show up in the logs, so add any it missed with
     Add blueprint (pick it from the list or type its name).
  2. Blueprints are sorted into categories (Armor, FPS Weapons, Ship
     Components and so on). Click a category heading to fold it away or open
     it. To move a blueprint to another category, or make your own, click it
     and then Category... on the right.
  3. Click a blueprint to see its ingredients, craft time and what you get
     back from dismantling it.
  4. "All blueprints" shows every blueprint in the game. Click "I have this"
     to put one on your list, or "Remove from my list" to take it off.

- Wikelo tab: the list on the left is every Wikelo offer, from the Star Citizen
  Wiki (it downloads by itself about once a week; Refresh offers gets the
  newest now, and it is saved so it works offline). Each offer shows a bar for
  how much of what it needs you already have. Choose I can do now to see only
  the ones you have everything for. Click an offer to see what it gives you,
  every item it needs, how many you have, and every place in your Inventory
  that holds some. Offers are grouped (Ships & vehicles, Armor, Weapons,
  Collectibles, Favors, Other); click a group name to fold it, and StarRunner
  remembers which ones you folded. Items match your Inventory by name (capitals,
  spaces and a quality tag like (Pristine) don't matter). Click Mark as wanted
  on an offer to keep it in a Wanted group at the top; when you add something
  it needs to your Inventory, it shows a small "new items" note until you have
  looked at it. Nothing is taken out of your Inventory when you do an offer, and
  the rank is only shown, not checked.
- HCN Radio tab: click a station on the left to tune in (click it again, the
  big cover or Stop to stop; the space bar works too). It keeps playing while
  you use the other tabs. The volume is next to the Play button. If a station
  won't play, Open in browser plays it on hcnradio.com instead. HCN Radio is
  a free community project shared here with their permission: visit
  hcnradio.com and join their Discord to support them.
  Sound: Direct plays it as it comes; FM, AM and SW (shortwave) make it
  sound like a real ship radio, with hiss, hum, crackle and fading.
  Mini player: a small ship radio that stays on top of your other windows
  (drag it anywhere; the pin turns staying on top on or off). The size
  button next to the pin switches between wide, tall and small, and
  dragging its bottom-right corner makes it bigger or smaller. How
  see-through each mini window is, is set on its own tab (Mini window transparency).
- HCN Radio theme: in Themes, next to Runner, the look of hcnradio.com.

GOOD TO KNOW
------------
- The Citizens tab only reads public pages on robertsspaceindustries.com.
  Nothing about you is sent anywhere.
- The Mining tab only looks at the box you picked on your screen, using
  the text reader built into Windows, and never touches the game. It needs an
  English text-reader language in Windows (Settings > Time & language >
  Language & region); most PCs already have it. Parts a player keeps private show as "-".
- The refinery timers only look at your screen when you press their key (or the
  button) and reads it with the text reader built into Windows. The picture
  is not saved or sent anywhere. Timers are kept in
  %APPDATA%\StarRunner\refinery.txt.
- Game data backup only copies your own files (keybinds, custom characters, and
  optionally USER.cfg and the game's attributes file) inside the StarCitizen
  folder, and zips of them in your backup folder (Documents\StarRunner Backups
  unless you pick another). Nothing is sent anywhere.
- The Wikelo tab downloads the list of Wikelo offers from the public Star
  Citizen Wiki (api.star-citizen.wiki) and only reads your Inventory file.
  Nothing about you is sent. The list is kept in %APPDATA%\StarRunner\wikelo.txt.
- The Hauling tab gets places and distances from UEX Corp (uexcorp.space), a
  public Star Citizen trade site, once a week. Nothing about you is sent.
- The Inventory tab only reads the game's log file (Game.log in the game's
  LIVE folder) to see where you last opened your inventory. It never changes
  anything in the game. If it can't find the log, use Tools > Find the game's
  log file. Your inventory is kept in %APPDATA%\StarRunner\inventory.txt.
- The Blueprints tab gets the recipes from the Star Citizen Wiki
  (api.star-citizen.wiki) once a week. Your blueprints and play time come
  from the game's log files and are kept in %APPDATA%\StarRunner. The RSI
  status comes from status.robertsspaceindustries.com. Nothing about you
  is sent.
- The HCN Radio tab plays HCN Radio's streams and gets what's playing and
  the station pictures from hcnradio.com. HCN Radio is run by HLN
  Corporation and is not part of StarRunner; the streams, pictures and logo
  are theirs. Nothing about you is sent.
- The Language Packs tab only writes to the game's language folder when you click
  the save button (and it backs up the old file first). Language packs come
  from public GitHub pages; nothing about you is sent.
- RSI has no official lookup service, so if RSI changes its web page some
  details may come up blank.
- Your recent lookups, settings and the Mining signature table are kept in
  %APPDATA%\StarRunner. Language Packs changes files and downloaded packs are kept
  in Documents\LangRunner, and your notes in Documents\StarRunner Notes.
- Updates: a few seconds after it starts, StarRunner checks GitHub for a newer
  version (it only reads the public release page; nothing is sent). If there
  is one, "Update available" shows at the top right; click it to update. With
  the installer, it downloads and runs the new installer for you; with the
  no-install zip, it opens the download page. Right-click "Check for updates"
  to turn the startup check on or off.
- Alerts and pop-ups: Home tab > Live game data settings... > Alerts and
  pop-ups... Pick which alerts you want, pop-up and/or sound, and how pop-ups
  look (the same as the mining overlay to start).
- Live game data comes straight from the game on your own PC (127.0.0.1) and
  never leaves it. With two PCs it goes from the game to your dashboard PC over
  your home network, never over the internet. Your passphrase is kept in %APPDATA%\StarRunner,
  encrypted for your Windows account. "Turn it on for me..." only adds or
  removes the line server.game.telemetry.enabled = 1 in the game's user.cfg;
  while that line is there the game's own switch can't turn it off, so use
  "Turn it off..." in the same window (or delete the line) to stop it.
- Two PCs: what the two StarRunners send each other is encrypted with a key
  made from your pairing code, and only PCs on your home network can connect.
  The dashboard PC keeps copies of the game's logs (at most 1 GB of old ones)
  in %APPDATA%\StarRunner\gaming-pc-logs. You can delete that folder.
  The firewall button adds two rules on the gaming PC (ports 2942 and 29427,
  private network and local addresses only).
- If something goes wrong, StarRunner-log.txt next to StarRunner.exe says what.
- To remove StarRunner: delete its folder and %APPDATA%\StarRunner.

Credits
- Live game data follows the Star Citizen SDK by Roberts Space Industries.
  Its Developer Terms and Licence are included as
  LicenseRef-StarCitizen-Developer-Terms.txt.
- The dashboard's ship pictures are made from Star Citizen ship models. Made by the community.
  Most of the models came from the fan-made sc-ships collection (huggingface.co/datasets/scsh/sc-ships). Thank you!
  StarRunner is not endorsed by or affiliated with the Cloud Imperium or Roberts Space Industries
  group of companies. All game content and materials are copyright Cloud Imperium Rights LLC and
  Cloud Imperium Rights Ltd. Star Citizen®, Squadron 42®, Roberts Space Industries® and
  Cloud Imperium® are registered trademarks of Cloud Imperium Rights LLC. All rights reserved.
- Ship cargo grid layouts (Hauling) come from sc-cargo.space (MIT license) and
  the Star Citizen Wiki (api.star-citizen.wiki). Thank you to both projects.
- The Waypoints tab's planet positions and day lengths (Stanton and Pyro) and quantum stops (Stanton) come from
  Star-Citizen-Navigation (github.com/Valalol/Star-Citizen-Navigation, Copyright (c) 2022 Valalol) and
  Citizen-Navigator (github.com/DayMan84/Citizen-Navigator, Copyright (c) 2026 DayMan84), both under the
  MIT License (text at the end of this file). Thank you to both.
- The Mining tab's "Can I break it?" uses the formula from mort13's Breakability Chart
  (github.com/mort13/BreakabilityChart, Copyright (c) 2026 mort13, MIT License, text at the end of this file).
  Laser, module and gadget numbers come from the Star Citizen Wiki. Thank you to both. It's an estimate, not official.
- The Mining ore finder's ore locations and percentages come from SCMiner (scminer.rocks).
  Thank you to them too. The numbers are a copy made at a game patch, so they can be a little behind.
- The Trade tab's prices come from UEX Corp (uexcorp.space), reported by players.
  They can be a little off from your server, so check the terminal before you buy.

MIT License (Star-Citizen-Navigation, Copyright (c) 2022 Valalol; Citizen-Navigator, Copyright (c) 2026 DayMan84;
BreakabilityChart, Copyright (c) 2026 mort13)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

