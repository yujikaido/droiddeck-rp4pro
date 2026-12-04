# Changelog

[README](README.md) · [Games](GAMES.md) · **Changelog** · [Fixes](FIXES.md) · [License](LICENSE)

Newest first. Each build is on the [Releases](../../releases) page; from fix43 on, the app's **Updates** page
offers new ones by itself.

## fix58: Tales of Graces f Remastered on the fast cores

A small build on top of fix57 with one game fix that applies by itself, and a fix to how many cores Windows sees.

- **Tales of Graces f Remastered runs about twice as fast.** It ran 17-18 fps in the field and about 23 in battle:
  Android kept its main threads on the RP4 Pro's slow A55 cores while the GPU sat mostly idle. fix58 runs it on the
  fastest cores (the four A78s here, read from the CPU clocks), and it runs about 33 fps in the field and over 30 in
  battle. A **Game cores** value set for the game in its Game environment still wins.
- **Windows sees every core a game is given.** Android can hold the app to fewer cores for a moment when a game
  starts (cores 0-5 on the RP4 Pro) and widen it a little later. A game given cores 4-7 then had only 4 and 5 at
  that moment, so Windows was told it had two cores and kept the game there while 6 and 7 sat idle. Windows is now
  told the cores the game was given.

Tested on the RP4 Pro: the update installs over fix57, and Graces starts on its own with "runs on the fastest cores" and "Windows sees 4 cores" in its log, its main thread on the fastest core and about 33 fps. Wine itself keeps its processes on three of the four cores it is given (4, 5 and 7 here); the game is not short of cores, so that is left for later.

## fix57: Star Wars: The Force Unleashed plays, Tales of Vesperia back to full speed

A small build on top of fix56, with two game fixes that apply by themselves.

- **Star Wars: The Force Unleashed (Ultimate Sith Edition) starts and plays with the controller.** Its .NET
  launcher stopped at ".NET Framework ... not installed", and the game ignored the controller because only the
  launcher writes the setting that selects one. fix57 starts `SWTFU.exe` directly and, when the game has no
  `Config.xml` yet, writes one with the controller selected at 1280x720. It also turns FEX's TSO off for this game,
  because the sound stutters with it on. Use Retroid's **High** performance mode; it is CPU-bound (about 31 fps on
  Standard).
- **Tales of Vesperia runs at full speed again.** On fix56 the game used a different prefix
  than before, and its settings started with anti-aliasing on (about 20 fps in towns and on the field). fix57 turns anti-aliasing off once per
  prefix. Set `antialiasing=1` in its `settings.ini` with the game closed to have it back.

Good to know:
- If the controller stops working in a game **and** in Steam's own menus, restart Steam. That happened once on
  fix56 and a Steam restart cleared it.

Tested on the RP4 Pro: the update installs over fix56, Steam starts signed in, Force Unleashed goes straight to
the game with the controller working, and its log shows the launcher skipped and TSO off.

## fix56: DroidDeck 0.7.11 underneath, without proot

DroidDeck released 0.7.11 on November 25. fix56 rebuilds this build on it: DroidDeck's own main release this time,
with the MaliBridge it ships (v0.5.5.4 and newer Mali fixes), and everything the RP4 Pro builds added carried over:
the Retro tab, the Network page, updates from this repository, the per-game fixes and the bridge fixes.

What 0.7.11 brings to the RP4 Pro:
- **No proot.** Steam and games run straight on Android instead of through proot, with less CPU overhead.
- **Faster SD card starts.** DroidDeck no longer walks every game folder on the card at each session start and
  launch.
- **The newer bridge**, and DroidDeck's rebuilt Settings with search, a tab bar you can rearrange (Retro and Network
  are tabs there too) and many smaller changes; see DroidDeck's own release notes.

Fixed in fix56:
- **Games on Proton Experimental closed right away on 0.7.11** (Turtles: Shredder's Revenge, Beyond Good & Evil).
  When 0.7.11 puts in the older DXVK this handheld needs, it removed Proton's `d3d8.dll`, and Valve's start-up check
  stops the game without it. fix56 leaves Proton's own file in place.
- **The RP4 Pro Wi-Fi and Bluetooth switches are gone.** DroidDeck now targets Android 14, where Android ignores
  those switches from apps; Steam's quick settings and Android's pull-down have both.

Good to know when updating from fix55:
- Android asks once for **All files access** for DroidDeck Mali.
- The first start downloads 0.7.11's new runtime pieces and Steam's client update. Your games, saves, settings and
  Steam login stay.
- 0.7.11 moves games to **DroidDeck-Proton 11-14.1**. Most run there (Ys Origin does), but **Turtles: Shredder's
  Revenge** and **Beyond Good & Evil** only start on **Proton Experimental ARM64**: in Steam, the game's Properties →
  Compatibility.

Tested on the RP4 Pro: Steam starts signed in without proot and with the Mali bridge on, the SD card library is
found, Ys Origin draws its rooms at 59 fps, Turtles and Beyond Good & Evil play on Proton Experimental, the Retro tab
starts RetroArch and closes it on the way back, the Network page lists the games on my NAS, and the Updates page
follows this repository.

Not tested yet: frame generation (LSFG, Win-FG), a download to the SD card, Steam's Move install folder, and the
Tales games.

## fix55: DroidDeck Mali v0.5.5.3 underneath

ASEbrahim released DroidDeck Mali v0.5.5.3 (on DroidDeck 0.6.9) on November 6. fix55 moves this build onto it,
app and bridge both, and keeps everything the RP4 Pro builds added: the Retro tab, the Network page, the per-game
settings, fast cores first and the bridge fixes.

What v0.5.5.3 brings, from its notes (most of it is for other phones; the ones that matter here):
- Xbox components download again, and so do GOG and itch.io; slow downloads retry instead of failing.
- When a game crashes inside the graphics driver, Steam and the session keep running.
- Mouse buttons and the wheel as on-screen keys, the controller as mouse and keyboard for games outside Steam, a
  heat level in the HUD, and 30/60 fps buttons next to the frame limit.

What fix55 adds on top:
- **Proton Experimental ARM64 stays the default.** v0.5.5.3 moved most games to DroidDeck-Proton 11. On the RP4 Pro,
  Turtles: Shredder's Revenge closed after a few seconds on it and plays fine on Experimental, where every game on
  the [Games](GAMES.md) page was tested. Games you set to another Proton yourself keep it.
- **SD card library:** with the card set up as internal storage, v0.5.5.3 dropped the card's games from Steam.
  fix55 keeps them.
- **Network page:** a **Play** button in an installed game's window starts Steam and then the game. It's greyed out
  while Steam is already open (Steam only lists games copied in during a session after it restarts) and while the
  game is still copying.
- **Games' own setup steps run:** some games install their own settings or sound drivers the first time Steam starts
  them. DroidDeck used to mark those steps as already done, so **Beyond Good & Evil** never started ("Application
  settings not correctly set", then "EAX not properly installed" in its settings). They run now.
- **Beyond Good & Evil sets itself up:** its blur and flare effects (a washed-out grey picture with streaks here)
  are turned off once at its first start, FEX's TSO is off for it (13-22 fps before, a steady 60 now) and it's
  capped at 60 so cutscene sound stays in sync. Nothing to change by hand; see [Games](GAMES.md).
- **RP4 Pro switches:** Setup → Launcher → RP4 Pro has Wi-Fi and Bluetooth switches.

## fix54: the Network page

This is the big one for me. I keep my games on my NAS, and getting them onto the RP4 Pro's SD card meant pulling
the card and copying through my PC. fix54 adds a **Network** page on the left rail that connects to a shared
folder (SMB) on a NAS, or on a Windows or Mac PC, so I can do it all from the handheld.

| Steam games on my NAS | Files: copy both ways |
|---|---|
| ![Network page, Steam games tab](screenshots/16-network-steam-games.jpg) | ![Network page, Files tab](screenshots/17-network-files.jpg) |
| **Settings: shares, copy speed, where games go** | |
| ![Network page, Settings tab](screenshots/18-network-settings.jpg) | |

**Steam games tab.** It finds the `steamapps` folder on the share (at the top or one folder down, or pick it in
Files) and lists every game in it with its cover and size. **Install** copies the game straight into Steam's
library on the device, so Steam sees it as installed: no download. It works the other way too: **Back up** copies a
game from the device to the share, and when the copy on the share is older, it updates only the files that changed.

**Files tab.** The share is on the left, the device on the right. Tap the circle next to a file or folder to pick
it. A **Transfer →** button shows under the left side when something there is picked, and **← Transfer** under the
right side, and it copies the picks into the folder open on the other side. With a controller: A opens, X picks,
Y transfers, B goes up a folder, LB/RB switch tabs.

**Settings tab.** **Add share** looks for servers on your network and lists them, so you can pick yours instead of
typing an address. After you type your user name and password, the folder button lists that server's shares. You
can also choose how many files copy at a time (1, 2, 4 or 8) and where Steam installs go.

How it behaves:
- Copies keep going in the background. A Wi-Fi drop makes them wait and carry on, and a cancelled copy picks up
  where it stopped.
- Each file lands under a temporary name first, and Steam's `.acf` is copied last, so a half-copied game never
  looks installed.
- It checks there's enough space before it starts.
- The password is either saved (locked with the device's own keystore) or not saved at all and asked once each
  time DroidDeck starts. Encrypted SMB 3 is a switch per share.
- The server's address only shows when you add or edit a share. Everywhere else a share goes by the name you gave it.

On mine (TrueNAS, over Wi-Fi) games with many files copy at about 35-50 MB/s; a single big file goes at about
20 MB/s for now.

**Also in fix54:**
- **Retro tab:** newly added games show up right away. DraStic (DS) starts the game instead of its menu. Files that
  aren't games are no longer listed as games. PS1 games packed as `EBOOT.PBP` are named after their folder. The
  emulator picker says that a RetroArch core has to be downloaded in RetroArch first (without it the game opens to
  a black screen).
- **Typing:** text boxes keep the keyboard docked at the bottom instead of Gboard covering the whole screen, and
  dialogs move up above the keyboard so you can see the box you're typing in.
- **SD card:** Steam's "Move install folder" to an exFAT card works now (it used to stop with "Disk write
  failure"). Games with tens of thousands of files reserve space on the card about 4-5 times faster. And turning
  the screen off no longer pauses Steam while it's still writing a download to disk.

Not tested yet: a full run through the Network page using only the controller.

## fix53: the MaliBridge v0.5.5.1 bridge

ASEbrahim released MaliBridge v0.5.5 and v0.5.5.1 on November 1. fix53 takes the new **bridge** (the part that
carries the games' graphics to the GPU) and moves this build's RP4 Pro fixes onto it: the Steam start-up fix, the
Ys Origin vertex guard, Tales of Symphonia's 2x multisampling and the cached upload switch. The app around it stays
as it was, so the Retro tab, the per-game settings and fast cores first are unchanged.

What the new bridge brings for this device, from its notes and code:
- Rendering speedups (ASEbrahim measured 5-14 % on his tablets).
- Fixes for black screens and flicker on older Mali drivers, and for Steam's menus and Balatro's missing text on
  r32p1, this device's driver.
- Its start-up GPU checks are no longer cut short when gamescope starts. Before, that could switch off texture
  decoding on the GPU on the RP4 Pro.

Tested on the RP4 Pro (top Performance mode, anti-aliasing off, no frame generation):

| | fix52 | fix53 |
|---|---|---|
| Steam start | works | works, Big Picture in about 20 s, no bridge errors |
| Ys Origin, a room | holds the 60 cap | 59.9 (60 cap), GPU about 30 % busy |
| Ys: The Oath in Felghana, the world | holds the 60 cap | 59.6 (60 cap), GPU about 20 % busy |
| Tales of Symphonia | reaches the opening movie | reaches the opening movie |
| Tales of Vesperia, town | about 42 | about 46 (33-53 by spot) |
| Tales of Vesperia, battle | about 60 | 55-60 |
| Sleep and resume | works | works, back to 59.7 fps |

Not tested yet: Tales of Symphonia's battles, Ys I's dialog, and a ScummVM game on this build.

## fix52: ScummVM games on the Retro tab

Point-and-click adventure games (King's Quest, Space Quest, Police Quest and the rest of what ScummVM plays) now
show on the Retro tab and start in the **ScummVM** app from the Play Store, where the touch screen works as the
mouse. Each game is a small file in a `scummvm` folder of your ROMs folder, named after the game, holding
ScummVM's id for it (`kq6-cd-win`; Game Options > ID in ScummVM shows it). Add the game in ScummVM once first.

The Retro tab used to pick a RetroArch core for a folder named just `scummvm`; it now keeps the ScummVM app there.

## fix51: leaving a Retro game closes its emulator

Leaving a Retro game with Home used to keep the emulator open in the background, with the game paused. It held
its memory while Steam games ran (memory is tight on the RP4 Pro with a Steam game up), and when DroidDeck itself
closed, for an update for example, Android brought that game back to the front.

DroidDeck now remembers which emulator a Retro game started in and closes it 5 seconds after you're back on any
DroidDeck screen, the Steam screen included. The emulator has written its save by then; if you go back into it
within those 5 seconds, it stays open. Tested with My Boy!.

One thing it can't do: Android keeps the emulator's entry in its recent-apps list, and can reopen it when DroidDeck
itself closes. One app can't remove another app's entry, so if a game ever pops up after an update, swipe the
emulator away in Android's recent apps.

## fix50: fast cores first for every game

Older PC games lock their main thread to Windows "CPU 0". On a PC that is a fast core; on the RP4 Pro's
Dimensity 1100 it is one of the four slow Cortex-A55 cores. That is what held Tales of Symphonia's battles at
15 fps until fix49 gave it its own setting.

fix50 does it for every game: just before a game starts, DroidDeck reads each core's top speed and has Wine number
them fastest first (`WINE_CPU_TOPOLOGY`, here `8:4,5,6,7,0,1,2,3`), so "CPU 0" is a fast core on any chip layout.
Games that don't lock themselves to a core run exactly as before. Of the six games checked (Symphonia, Ys Origin,
Oath, Ark, Ys I, TMNT), only Symphonia locks a core; its fix49 entry was written for this chip only, so it is
gone, and DroidDeck takes it back by itself on first start.

It stays off when a game has its own `WINE_CPU_TOPOLOGY`, when you choose **Game cores**, when all cores run at the
same speed or core 0 is already a fast one, or with `BL_FAST_CORES_FIRST=0`.

## fix49: Tales of Symphonia at full speed, on v0.5.4.2

This build also carries fix46 to fix48, which were never released on their own.

- **Tales of Symphonia battles: 15 fps -> 30 (the game's cap), 60 on screen with LSFG 2x.** The game locks its
  main thread to "CPU 0". On a PC that is a fast core; on the RP4 Pro it is one of the four slow Cortex-A55 cores,
  so the whole game ran on the weakest core while the fast A78s sat idle. DroidDeck now tells Wine to number the
  cores fast-first for this game (`WINE_CPU_TOPOLOGY`, from its known-games table), so "CPU 0" is an A78. It also
  loads faster. Best setting: Retroid **Performance** mode (the middle one) with **LSFG 2x**: about 60 fps on
  screen with the GPU at half load. On **Standard** the fast cores slow down too far and battles drop to about 12.
- **Rebased on ASEbrahim's DroidDeck Mali v0.5.4.2** (fix46), with all the RP4 Pro fixes and the Retro tab on top.
- **Anti-aliasing switch for Ys Origin** (fix47): a card on the game's Launch settings, 4x or Off. Off takes the
  Search Party's Base from 45 to 77 fps; 4x has smoother edges. It changes only that one setting in the game's
  own settings file.
- **Ys Origin: the real cause of the white rooms** (fix48): like Oath, it was Microsoft's own `d3dx9` under FEX.
  DroidDeck now switches Ys Origin to Wine's built-in `d3dx9` by itself, and effects that had been hidden are back:
  the brazier fire and the statue glow.
- **The Frame limit now caps DXVK games too** (fix48). Steam -> Settings -> Display -> Frame limit used to cap only
  the screen, so a game without vsync kept rendering past it. At 60 it now holds exactly 60.0 fps, and in Ys Origin
  the GPU drops to its lowest clock (about 47 % busy), which saves battery.

## fix45: Ys: The Oath in Felghana draws its world

In the DirectX 9 version, a loaded save showed only the HUD on black. The game was drawing the world, but every
world matrix came out as NaN: they come from Microsoft's own `d3dx9` library, which gets them wrong under FEX
(the x86 emulator). Wine's built-in `d3dx9` gets them right, so DroidDeck now switches Oath to it by itself (its
known-games table). Icebound Cave runs at 69 fps. Details in [FIXES.md](FIXES.md).

| Before: only the HUD on black | After fix45: 69 fps |
|---|---|
| ![Oath before](screenshots/14-ys-oath-icebound-cave-before-black.jpg) | ![Oath after](screenshots/15-ys-oath-icebound-cave-after-fix45-69fps.jpg) |

## fix44: Tales of Symphonia starts

It used to close at once and drop back to the Steam page. The game asks for 2x anti-aliasing (MSAA), and this
GPU only does 1x and 4x. DXVK tells the game 2x is there, then can't make it, so the game quits. A new bridge
erratum, `msaa2_as_4`, offers 2x and quietly makes it with 4 samples, so any game that asks for 2x is covered.
On fix43 it shows up in the app's **Updates** page.

## fix43: updates from this repository

The app's **Updates** page now follows this repository's releases. Before, it offered the official MaliBridge
APKs, which won't install over this build (another signing key) and leave out these fixes. On fix42 or older,
install fix43 by hand once; after that, new builds show up in Updates.

## fix42: v0.5.4.1 from source, and the Retro tab

fix42 is built from source on DroidDeck Mali v0.5.4.1, so it replaces the whole app. It's signed with the same
personal debug key as fix14, so it installs over it.

![The Retro start screen](screenshots/13-retro-start-screen.jpg)

- **Rebased on DroidDeck Mali v0.5.4.1.** The bridge fixes now sit on top of ASEbrahim's v0.5.4.1 release. Steam,
  Ys I, Ys Origin's rooms and sleep/resume have been checked on it.
- **A Retro tab.** A front end for your emulators, built into DroidDeck so Steam games and retro games live in
  one place (inspired by Daijishō, see [Credits](README.md#credits)). Retro in the side bar opens a start screen
  like Steam's: covers from your own library drift past, with **Play Retro Games** and a Settings sheet. Play
  opens retro mode over the whole screen, with two tabs:
  - **Library:** a card per system. L1/R1, or D-pad down to the systems strip and then left/right, flips
    between them. A system's games open as a list (the selected game's screenshot or cover beside the titles;
    Ⓧ switches between the two) or as a box-art grid. B steps back one level at a time.
  - **Settings:** each system's emulator in a pop-up list (RetroArch cores, My Boy!, PPSSPP, Dolphin, DraStic
    and so on), your ROM folders, the default view (list or grid) and list picture, and wallpaper packs.

  It picks up your existing `Roms` folders on internal storage and the SD card. Covers, screenshots and game
  info (genre, year, developer) come from libretro's databases, and PSP, GameCube and cartridge games are named
  from the disc or a checksum rather than the file name. It has favorites (★) and recently played. Every game
  starts fresh: an emulator left running in the background is closed first, so a new game never comes up as
  the old one or a black screen, and Home from a game brings you back to retro mode where you were. See
  [Games and BIOS files](README.md#games-and-bios-files).
- **An opt-in cached memory switch** for games that write to GPU memory one byte at a time (see
  [Device tips](README.md#other-tips)). It's off unless you turn it on for a game.

## fix14 and earlier

The stock v0.5.4 APK with three libraries replaced: Steam starts, SD-card games run, Ys Origin's white rooms
are gone, "press Play twice" no longer crashes, and LSFG works on the Vulkan 1.1 driver (fix14). Each is a row
in [FIXES.md](FIXES.md); [`docs/PROGRESS-LOG.md`](docs/PROGRESS-LOG.md) has the day-by-day log.
