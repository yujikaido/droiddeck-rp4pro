# Games tested

[README](README.md) · **Games** · [Changelog](CHANGELOG.md) · [Fixes](FIXES.md) · [License](LICENSE)

Retroid Pocket 4 Pro, fix13 to fix56, Proton Experimental, default DroidDeck settings unless noted. Add a row
for each game you try; "Playable" means a full session without crashes or rendering faults.

| Game | Install | Status | FPS | Notes |
|---|---|---|---|---|
| Teenage Mutant Ninja Turtles: Shredder's Revenge | SD card | Playable | 60 average | D3D11 via DXVK, 1280x720, frame generation on; about 20 s black screen at start while shaders compile (normal) |
| Ys Origin | SD card | Playable | 60-69 in rooms, 61 title; Search Party's Base 45 with 4x anti-aliasing, 77 with it off | D3D9 32-bit; white rooms fixed (fix48: Wine's built-in `d3dx9`, fire and glow effects back); anti-aliasing switch on the game page (fix47); refractive floors 50-60; Win-FG 2x and LSFG 2x (fix14) work |
| Ys I & II Chronicles+ (Ys I) | SD card | Playable | 60 field and dialog | D3D9 via DXVK plus Zink; dialog scenes ran at 5-11 fps until the FEX preset for this game was set to **Performance** (TSO off), see [Device tips](README.md#other-tips) |
| Tales of Symphonia | SD card | Playable (fix49) | 30 in battle (the game's cap), 60 shown with LSFG 2x | D3D9 via DXVK; quit at start until fix44 (`msaa2_as_4`); battles ran 15 fps until fix49 moved the game off a slow core. Use Retroid **Performance** mode or higher: on Standard, battles drop to about 12 |
| Ys: The Oath in Felghana | SD card | Save loads and draws (fix45); play not tested yet | 69 standing in Icebound Cave | D3D9 via DXVK; showed only the HUD until fix45 switched it to Wine's built-in `d3dx9`. The DirectX 8 version also works (45 fps) |
| Ys VI: The Ark of Napishtim | Internal storage (SD card before) | Starts and runs | about 73 standing in the field | D3D9 via DXVK; works as installed. Steam asks which version to start: pick "Play Ys VI". If it closes a second after starting, see the tip below the table |
| Tales of Eternia Remastered | SD card (exFAT) | Playable | about 53 in towns and battles | Needs an **exFAT** card or internal storage: on FAT32, Steam stops with "Not enough disk space" (one folder holds 9,362 files, more than a FAT32 folder can list). Copied from a PC instead of downloaded, see the tip below. About a minute to start from a slow card |
| STAR OCEAN THE SECOND STORY R | SD card (exFAT) | Playable | towns ~60, dungeons 50-60, field battles 34-47, open views (outside Krosse) 12-25 | Settings: Anti-aliasing None, Render Distance 0.5, Cull Distance shortest, Depth of Field off, Shadows Low. Open views max out the GPU. Frame generation off: it lowers real frames here. Settings may carry over from a PC. Loads 30-60 s from a slow card |
| Tales of Vesperia: Definitive Edition | Internal storage | Playable | about 60 in battle, 51-57 in the field, about 42 in towns (fix53: about 46) (with anti-aliasing off, no frame generation) | With anti-aliasing on it ran about 27 in battle and 17 in towns. No graphics menu was found in the game, and a new game prefix starts with it on. fix57 turns it off by itself once per prefix (`antialiasing=0` in `settings.ini`, in the prefix under `AppData\Local\BANDAI NAMCO Entertainment\Tales of Vesperia`); set it back to 1 there with the game closed to have it on. Frame generation off feels smoother at these speeds. Short stutters on first visits to new areas |
| Tales of Graces f Remastered | Internal storage | Starts and runs (story start; towns not reached yet) | about 33 in the field and over 30 in battle on the fast cores (before: 17-18 field, about 23 battle) | Unity, D3D11 via DXVK, DroidDeck-Proton 11-14.2, Retroid **High** performance mode. Android kept its main threads on the slow A55 cores while the GPU sat mostly idle. fix58 runs it on the fastest cores by itself (on fix57 or older, set **Game cores** to `4-7` in its Game environment) |
| Beyond Good & Evil | SD card | Playable with fixes (fix55) | 60 (was 13-22) | D3D8 32-bit, 1280x720. Before fix55 it stopped with "Application settings not correctly set" and Game Settings with "EAX not properly installed". fix55 applies its fixes by itself (blur and flare off, FEX TSO off, 60 fps cap), see the notes below the table |
| STAR WARS: The Force Unleashed Ultimate Sith Edition | SD card | Playable (fix57) | 31 on Retroid Standard mode, faster on High | D3D9 32-bit, Proton Experimental ARM64. On fix56 its .NET launcher stops at ".NET Framework ... not installed" and the game ignores the controller. fix57 starts the game (`SWTFU.exe`) directly, writes the launcher's `Config.xml` with the controller selected (1280x720), and turns FEX's TSO off for it (the sound stutters with it on). It is CPU-bound: use Retroid's **High** performance mode |
| | | | | |

Status words: Playable / Playable with issues / Starts, not playable / Does not start. Please also say
whether the game is on internal storage or the SD card, and the frame-generation setting if it was on.

## Tips

- **On fix56 a game doesn't start?** DroidDeck 0.7.11 moves games to DroidDeck-Proton 11-14.1. Most run there, but
  Turtles: Shredder's Revenge and Beyond Good & Evil only start on **Proton Experimental ARM64**: in Steam, the
  game's Properties → Compatibility.
- **Every game closes about a second after starting?** Steam updated Proton while it was running, and the update
  put back a graphics layer (DXVK 3) that the Mali chip can't run. Close Steam in DroidDeck and open it again:
  DroidDeck puts its Mali version (DXVK 1.10.3) back when Steam starts.
- **Slow downloads to the SD card:** Steam writes downloads in scattered pieces, which many cards handle slowly.
  Internal storage is much faster, and Steam's *Local Network Game Transfers* can copy a game from another PC at
  home that has it installed. To fill the card from a PC instead, copy the game's folder from
  `steamapps\common` **and** its `appmanifest_<id>.acf` file into
  `Android\data\com.droiddeck.launcher.mali\files\steam\steamapps` on the card (close Steam on the handheld
  first). Steam then sees the game as installed and downloads nothing. Without the `.acf` file it downloads it all
  again.

## Per-game notes

- **Ys Origin:** before/after screenshots of the white room, LSFG and Win-FG are in [FIXES.md](FIXES.md#screenshots).
- **Ys I & II Chronicles+:** set its FEX preset to **Performance** (TSO off) for full-speed dialog scenes.
- **Tales of Symphonia:** needs fix44 or later to start, fix49 for full speed. The game locks its main thread to
  "CPU 0", a slow Cortex-A55 on this chip; DroidDeck numbers the cores fast-first (`WINE_CPU_TOPOLOGY`), by
  itself: for this game in fix49, for every game since fix50. Best: Retroid **Performance** mode (the middle one) with **LSFG 2x**, about 60 fps on screen.
- **Ys: The Oath in Felghana:** needs fix45 or later for the DirectX 9 version; DroidDeck sets it up by itself.
  Before/after screenshots are in the [CHANGELOG](CHANGELOG.md#fix45-ys-the-oath-in-felghana-draws-its-world).
- **Ys VI: The Ark of Napishtim:** Steam's launch menu offers four entries; "Play Ys VI" is the DirectX 9 game.
- **Beyond Good & Evil:** needs fix55 or later: earlier builds marked the game's own settings and EAX installers as
  already run, so it never started. fix55 sets it up by itself, nothing to change by hand:
  - The game's **Antialiasing** (a full-screen blur, not anti-aliasing) and **Flare** are turned off once, at the
    first start: with them on the picture is a washed-out grey with streaks. Turning them back on in Game Settings
    sticks.
  - FEX's main TSO is off for this game: with it on, the game's main thread maxes out a fast core at 13-22 fps;
    off, a steady 60. A FEX preset you pick for the game yourself still wins.
  - Capped at 60 fps in DXVK: Steam's 60 fps limit didn't hold (about 65) and cutscene sound drifted.
