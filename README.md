# Mario 64 MR for Apple Vision Pro

<p align="center"><img src="media/mario-out-of-the-game.gif" width="400" alt="Reaching into the game window, picking Mario up and setting him down on a real table, where he runs around and jumps back in"></p>

Mixed reality Super Mario 64 on Apple Vision Pro. Play the whole game in a window floating in your room, then reach
in, pick Mario up and carry him out onto your desk.

- **The window**: the game in 3D behind a window in your room, its edges fading out into the room. Move it, resize it
  with both hands, or squeeze it shut into a cartridge you can pick up and throw onto your table.
- **The title screen**: the original Goddard code, compiled from the decompilation. Stretch Mario's face with
  both hands.
- **The whole game**, drawn at the headset's own rate (90 to 120 frames a second), smoothly between the game's frames.
- **Mario out in your room**: pinch him out of the window and he runs on your furniture, and jumps back in. Goombas,
  Koopas and other enemies come out too.
- **Diorama**: put the window down on a table and the whole level rises out of it, a little world you can walk
  around, move, turn and scale while you play.
- **Surroundings**: one of the game's courses all round you, in place of your room.
- **Play as anyone** in the game who walks, from a Goomba to Bowser.
- **Mario 128**: the disc stage, on a real table, up to 128 Marios.
- **A treasure chest** of enemies, power-up boxes and more Marios to put into the level.
- **Texture packs** made for the PC port, HD ones too.

This is a fork of [Lucas Martinic](https://lucasmartinic.com)'s [Mario 64 MR](https://github.com/lucas-martinic/mario64mr),
which made Mario 64 MR for Meta Quest, the Steam Frame and PICO. For those headsets, go there: this repository is
the Vision Pro app.

**Nothing of Nintendo's game is in this repository: no data and no code.** You need your own copy of Super Mario 64
(US). The tool here makes the game from your ROM on your own Mac and builds it into the app:

- the game's **data** (textures, sounds), extracted from your ROM with the [sm64ex](https://github.com/sm64pc/sm64ex)
  PC port's own tools;
- the game's **code**, compiled for the headset from the community's public sources: the
  [SM64 decompilation](https://github.com/n64decomp/sm64), sm64ex and [libsm64](https://github.com/libsm64/libsm64),
  with Mario 64 MR's changes (`native/`).

## What's here

| | What it is |
| --- | --- |
| `visionos/` | The Apple Vision Pro app: an Xcode project you build yourself ([how](#building-it)) |
| `install_mario64mr.py` | Makes the game from your ROM, ready for Xcode |
| `native/` | Mario 64 MR's changes to the game's sources, applied by the tool |

## Building it

visionOS runs no code that isn't signed into the app, so there's no app to download: you build it yourself in
Xcode, with the game made from your ROM inside it, and run it on your headset from there.

### You need

- An **Apple Vision Pro**.
- A Mac with **Xcode 26** or later, and its **visionOS** platform (Xcode › Settings › Components), and about 4 GB
  of free space.
- The command line tools: `xcode-select --install` gives you `git`, `make`, `patch`, a C compiler and `python3`.
- An **Apple ID**, signed in under Xcode › Settings › Accounts. A free one works (see the 7-day limit below).
- Your own **Super Mario 64 (USA)** ROM: `.z64`, `.v64` or `.n64`, SHA-1 `9bef1128717f958171a4afac3ed78ee2bb4e86ce`.
- Optional: [XcodeGen](https://github.com/yonaskolb/XcodeGen) (`brew install xcodegen`). If it's installed, the
  project is made again from `visionos/project.yml`.
- Optional: a gamepad (DualSense, Xbox) or PS VR2 Sense controllers, paired with the Vision Pro in Settings ›
  Bluetooth. A keyboard works too.

### Steps

1. Get this repository on your Mac:

   ```
   git clone https://github.com/mikedinicola/mario64mr.git
   cd mario64mr
   ```

2. Check your ROM (it takes a second, and needs nothing else installed):

   ```
   python3 install_mario64mr.py "Super Mario 64 (USA).z64" --check
   ```

   It should say `ROM: Super Mario 64 (USA), ..., SHA-1 matches`. If not, it says what the file is instead (another
   region, a ROM hack, a bad dump, a zipped ROM...); see [Troubleshooting](#troubleshooting). The tool always checks
   it first anyway: with a wrong ROM, nothing is downloaded or built.

3. Find your **team ID**: Xcode › Settings › Accounts, choose your Apple ID, and it's the 10-character code by your
   team (for a free Apple ID, "Personal Team"). Pick a **bundle identifier** of your own, such as
   `com.yourname.mario64mr`.

4. Make the game for visionOS, with your ROM, team ID and bundle identifier:

   ```
   python3 install_mario64mr.py "Super Mario 64 (USA).z64" --visionos --team ABCDE12345 --bundle-id com.yourname.mario64mr
   ```

   The first run takes a while: it downloads the sources, extracts the game's data from your ROM and builds the
   three libraries as XCFrameworks, for the headset and the simulator. It puts them and the game data in
   `visionos/Build` (never committed), writes your team and bundle identifier to `visionos/Local.xcconfig` (not
   committed either), and opens `visionos/Mario64MR.xcodeproj` in Xcode. Add `--label my-label.png` to put your own
   label on the cartridge ([Your own cartridge label](#your-own-cartridge-label)), or `--no-open` to leave Xcode
   closed. Without `--team`, choose your team and a bundle identifier under Signing & Capabilities in Xcode instead.

5. Pair the Vision Pro with Xcode. With the headset on and on the same Wi-Fi as the Mac, open Settings › General ›
   Remote Devices on the Vision Pro, then in Xcode open Window › Devices and Simulators: the headset shows up there.
   Pair it, and enter the code the headset shows.

6. Turn on **Developer Mode** on the Vision Pro (Settings › Privacy & Security › Developer Mode; it appears once the
   headset has been paired with Xcode). The headset restarts; confirm it when it asks.

7. In Xcode, choose your Vision Pro as the run destination (at the top of the window) and press **Run** (⌘R). The
   first time, the headset may say the developer isn't trusted: on the Vision Pro open Settings › General › VPN &
   Device Management, trust your Apple ID, and press Run again.

Or choose the **visionOS simulator** as the run destination: everything but your hands, the room's surfaces and the
controllers works there.

### Updating and running it again

With a free Apple ID the app stops opening after 7 days: open the project in Xcode and press Run again. Your saves
and options stay.

To update, `git pull`, run step 4 again so the libraries are built from the new sources, and press Run.

The ROM can't be swapped in the app: the tool builds the game code from it, so it goes in when you build.

## Playing

**The window**
- The game opens in your room, in 3D behind a window floating in front of you, its edges fading out into your room.
  Play with a paired gamepad, Sense controllers or a keyboard. Press the Digital Crown to go to a flat window, and
  **Open a window into the game** there to come back.
- Pinch its edge or the handle under it to move it, with both hands to resize it, or just look at the edge or the
  handle and pinch from where you are.
- Squeeze the window shut with both hands and it closes into a cartridge: pinch it to pick it up and throw it (it
  lands on your tables), or pinch it with both hands and pull it open into the window again. (Launched with
  `-cartridge`, the game starts as the cartridge instead.)

**The title screen**
- Pinch Mario's face with both hands and pull.
- To start, pinch "PRESS START", press Start, or pinch with your palm up.

**Your hands in the game**
- Pinch Mario to pick him up, carry him out of the window and let go: he lands in your room and runs on it (on what
  the headset has scanned of your room). Carry him back in, or let him jump back through the window.
- A Goomba, a Koopa or another enemy or NPC pinched through the window can come out too: put it down on a table and
  it walks about there, until you carry it back in or it walks back through the window. (Not bosses, racers,
  Thwomps, Piranha Plants or others on a scripted path.)
- What else your hands can do (collect, squash, pick up enemies) is switched in Options › Cheats › Hands.

**The treasure chest**
- It floats just past the window's lower right corner. Touch it with a fingertip, or look at it and pinch, to open
  it (and again to close it): enemies, power-up boxes and another Mario float above it as tiles.
- Pinch a tile and it's in your fingers, to carry into your room or through the window into the level; look at a
  tile and pinch, and it's put down in the level near Mario.

**Diorama (tabletop)**
- Hold the window by its handle (or its lower part) down near a table and let go over the glowing circle: the level
  rises out of it as a diorama, sky and HUD gone. Play on as usual: the stick moves Mario the way you're looking.
- Look at it and pinch (anywhere, your hand can stay in your lap) to move it, up and down too, with both hands to
  turn and scale it; pinching its base works too.
- The gamepad's right stick (the arrow keys on a keyboard) turns it left / right and zooms it up / down, in place of
  the camera. Click it in (R3, or C on a keyboard) to bring Mario back to the middle of the base (it then turns about
  him there). Click the left stick in (L3, or V on a keyboard) to step its zoom: smallest, middle, largest, and round
  again.
- The level follows Mario up and down, so you always see the ground under him: when he climbs a mountain it sinks
  into the table (whatever falls below the table is cut away), and when he goes down it rises off it.
- Walls don't hide the rooms: the ones on your side of a room are cut away, and so is any wall between you and
  Mario, so you see in wherever you stand (Options › Game › Diorama walls).
- The treasure chest sits on the table beside the base, on your right, and the character button on your left; both
  move with the base.
- Pausing (or someone's words, a sign's) puts the game's screen on a panel where you're looking, a little below your
  eyes, with the pause menu and the options on it, until you go back to playing.
- The diorama goes on through the whole game. Out of a level (the star select, the title, the file select) the
  game's in a window where you're looking; then the next level rises out of the base, Mario at its centre. Press the
  Digital Crown to end it: the window comes back in front of you (press it again for the flat window).

### Controls

**Gamepad.** With a DualSense: Cross = A, Square / Circle = B, L2 = Z, R2 (or R1) = R, L1 = L, right stick = C
buttons, Options = Start. An Xbox controller works the same way.

**Keyboard.** WASD = stick, arrows = C buttons, Space = A, Shift = B, Z = Z, Q = L, E = R, Return = Start.

**PS VR2 Sense controllers** (visionOS 26). The right one alone, your left hand free for Mario:

| Sense (right) | N64 |
| --- | --- |
| Stick | Stick |
| R2 | A (jump) |
| Cross | B |
| R1 | Z |
| Circle held + stick | C buttons (camera) |
| Circle tap (without the stick) | R |
| R3 (stick click) or Options | Start |

Both, and the left controller is your left hand (hold L1 to pick Mario up, carry him and let go):

| Sense | N64 |
| --- | --- |
| Left stick | Stick |
| Right stick | C buttons (camera) |
| R2 or Cross | A (jump) |
| R1 or Circle | B |
| L2 | Z |
| Square or Triangle | R |
| R3 (stick click) or Create | Start |
| L3 (stick click), in a diorama | Zoom: smallest, middle, largest |

L1 or R1 (the grip) takes the cartridge, the window's frame and the diorama's base as a pinch does. Holding them, R2 /
L2 opens the cartridge or closes the window, and the stick up or down resizes the window (on the base: up / down
scales it, left / right turns it).

### Mario 128 in your room

While you're playing a course, the flat window's **Mario 128** button (beside Texture packs) opens the room for the
disc stage played on a real table:

- Mario floats in front of you, about 2 cm tall. Pinch him and he hangs from your fingers.
- Let go of him over a table, or the floor, at most 35 cm above it. The stage is put down there: the room's own
  surfaces are its ground, out to about a metre around him. He drops onto it, and the box picture (about 18 cm across)
  is laid out ahead of him, away from you, wherever there's table under it.
- Let go of him anywhere else and he waits there to be picked up again.
- Pick up a box and another Mario comes out, as on the disc, up to 128 Marios, with their count floating over the
  picture.
- A real edge, such as a table's, works as the disc's rim. Whatever goes over it, Marios or boxes, falls and comes
  back from the sky onto the table. The other Marios keep to the table, except when they throw a box or roll another
  Mario over its edge on purpose.
- On the floor there's no edge, and none is made up. There's no tilting or reshaping either: the D-pad does nothing.
- The stick moves Mario the way you look. Press the Digital Crown to end it and go back to the flat window, Mario at
  the castle's pipe.

### Play as anyone

Mario can be played as anyone in the game who walks: Goomba, Bob-omb, Toad, Peach, Yoshi, Koopa, Ukiki, Tuxie and the
big penguin, Chuckya, Bully and Chill Bully, King Bob-omb, a Bob-omb Buddy, Spindrift, Monty Mole, Mips, Moneybag,
Scuttlebug, Heave-Ho, Mr. Blizzard, Bowser, Whomp and King Whomp, Thwomp, Chain Chomp and the Piranha Plant. Past the
window's upper right corner stands a little figure of whoever you're playing as, slowly turning. Touch it with a
fingertip, or look at it and pinch, and everyone stands in rows over the window's top; pinch one, or look at one and
pinch, to play as them. It's also Options › Game › Character.

- Each is their natural size: Bowser towers over where Mario would be, a Goomba is knee-high.
- They move as Mario does (his moves, his reach, what can hurt him), with their own walk, run, jump and attack
  animations. Those with no legs (Thwomp, Chain Chomp, the Piranha Plant) hop along instead, leaning into it.
- Every other Mario is them too: the ones out of the treasure chest, and all of Mario 128's on the disc stage, each
  with their own animations and jump.
- Each jumps to suit their build, as a share of Mario's jump: a Goomba's is stubby (40%), a Bob-omb's or a Bully's
  half, Bowser's 70%, Toad's, Peach's, Yoshi's and a Koopa's the same as his, Ukiki's higher (125%). Knockbacks,
  bounces off enemies and springs stay as they were.
- Fliers (Hoot, Lakitu, Boo) and swimmers (Cheep Cheep, Unagi, Dorrie) aren't here yet: they'll really fly and
  swim, later.

### Surroundings

Options › Room › Surroundings puts one of the game's courses all round you in place of your room: Castle Grounds,
Castle Courtyard, Bob-omb Battlefield, Whomp's Fortress, Jolly Roger Bay, Cool, Cool Mountain, Lethal Lava Land,
Shifting Sand Land, Snowman's Land, Tall, Tall Mountain or Tiny-Huge Island, with their water, lava, sand, trees and
the pieces each places (the castle's tower, Tall, Tall Mountain's ledges). You stand on the ground where the level
starts Mario, facing into it, the course's sky all round you; the window, Mario and everything else in the room show
over it. Options › Room › Room nearby keeps your room around you, 2, 4 or 6 m out, with the course beyond it.
Choosing Your room (the default) turns it off.

### Your room, remembered

visionOS scans your room afresh every launch, and lets go of parts of it as you move about. Mario 64 MR keeps what it
let go of, and saves the room every 20 seconds against a world anchor, which visionOS finds again the next time you're
in the same room: the room from before comes back at once, filling in what the scan hasn't reached yet, and the room
fills in more each time you play. Wherever the scan sees something again, its new view replaces the saved one;
anything it hasn't seen again in 3 launches (furniture moved, or gone) is forgotten. Up to 8 rooms are kept, saved
again as the room closes, and left out of backups. Options › Room › Forget the room wipes them all and starts afresh.

### Texture packs

Texture packs made for sm64ex (the PC port), HD ones too, work here. In the app's window, choose **Texture packs**,
then **+**, and pick the pack in the Files app: a `.zip`, or a folder, with a `gfx` folder in it (where it is in the
zip or folder doesn't matter). Turn packs on and off there, or remove them. Where two packs have the same texture, the
lower one in the list wins. The game uses them from when it next starts: the sheet offers to quit it, then open it
again from the Home View. They're kept in the app's folder (Files app › Mario 64 MR › sm64 › res, and res-off for the
ones turned off), so you can also copy zips straight in there. The title screen's face uses them too; Mario out in
your room keeps the ROM's look, as do the sounds.

### Your own cartridge label

The cartridge has a plain label: the real one is Nintendo's artwork, so it can't come with the app. You can put your
own on it, for example a photo or scan of your own cartridge's label:

- a **PNG or JPEG**, **square** (1024 × 1024 looks sharp);
- the label **in the middle**, as tall as the picture (a real label's shape fills about 87% of its width); what's
  left at the sides doesn't show.

Add it when you build (`--label my-label.png` in step 4), or copy a `label.png` or `label.jpg` into the app's folder
in the Files app at any time (it wins over one from `--label`).

### Options

Pause the game (Start), then press **R** for the options. Move with the stick or the D-pad, change with left / right,
A to pick, B to go back. Changes apply at once, and are kept between runs.

| Option | What it does |
| --- | --- |
| Graphics › Resolution | The headset's render quality: 100% is its own, 70% the least it allows, 150% the most |
| Graphics › Anti-aliasing | MSAA 2x or 4x in your room |
| Graphics › Foveation | On (any level) or off. It changes the next time you open a window into the game |
| Graphics › Textures | The game's textures in the distance: as the N64 drew them (they shimmer far away), or smoothed with mipmaps, or mipmaps with 2x to 16x anisotropic filtering |
| Graphics › Back to defaults | Puts all the graphics options back as they were |
| Game › Character | Who Mario's played as ([Play as anyone](#play-as-anyone)); also the button past the window's upper right |
| Game › Hands | Gloves: Mario's white gloves, following your fingers joint by joint, over your hands wherever the game is (the window, the level, Mario out in your room), your own hands everywhere else. Your own: visionOS draws your hands over everything, as other apps do. Gloves don't show on hands holding Sense controllers |
| Game › Diorama walls | Cut away (default): in a diorama, the walls and ceilings on your side of a room are left out so you see in, and so is any wall between you and Mario. Shown: every wall drawn |
| Game › HUD | The lives, coins and stars counters on or off |
| Room › Start in | Window (default): the app opens on the window in your room. Diorama: it opens on a diorama, its base on the table in front of you (or the floor, if it finds no table in 3 seconds), the title and file select in a window over it until the first level rises out of the base. The Digital Crown out of it opens the window as usual |
| Room › Surroundings | Your room (default), or one of the game's courses all round you ([Surroundings](#surroundings)) |
| Room › Room nearby | With a course round you: Hidden (the course everywhere), or your room kept 2, 4 or 6 m round you |
| Room › Room mesh | Shown: the room as the game has it, what Mario stands on and bumps into out in it (and on the Mario 128 stage), drawn over it see-through and outlined: floors green, walls orange, ceilings red. For finding the invisible walls a scan left (a curtain, a chair's back, a bit of floor that came out as a slope). Where the scan has a gap in a table or the floor that the headset's plane detection did find (a dark tabletop, a rug in dim light), the plane is laid in, in 5 cm strips, solid for Mario too; and where the scan is lumpy within 2.5 cm of a plane (a rug, a tabletop), it's put flat onto it. What visionOS labels floor, table, seat or bed is smoothed; what it takes for walls is straightened onto the wall's plane (within 3 cm), and where the scan has none of a wall, it's laid in. Hidden by default |
| Room › Forget the room | Wipes every room saved from before ([Your room, remembered](#your-room-remembered)) and starts saving afresh from what's scanned now |
| Sound | The music, sound effects and ambience volumes |
| Cheats | The PC port's cheats, and under Hands what your hands can do in the game: collect, squash, pick up enemies, and the treasure chest |
| Bring Mario back | Out in your room or held: back into the game where he went out (or was picked up) |

Refresh rate and sharpening aren't in the menu: visionOS sets them itself.

## Troubleshooting

- **The ROM is turned down**: the tool only takes an unmodified dump of **Super Mario 64 (USA)**, and says why not:
  - *Japan / Europe / Shindou edition*: only the USA version is supported (the game is built from the
    decompilation's US version).
  - *contents differ* or *24 MB / 64 MB instead of 8 MB*: a ROM hack, a patched or trainer ROM, or a bad dump.
    Use a clean dump of your cartridge.
  - *a .zip / .7z archive*: extract it, and give the `.z64`, `.v64` or `.n64` file inside.
  - *not a Nintendo 64 ROM* or *an N64 ROM of ...*: the wrong file.

  `.z64`, `.v64` and `.n64` byte orders all work; the SHA-1 is checked as `.z64`.
- **The tool fails building**: check that `make` and a C compiler work (`cc --version`). Then delete
  `Mario64MRData-work/` and run it again.
- **Xcode can't find the libraries or the game data**: run step 4 again (after every `git pull` too), so
  `visionos/Build` is made from the current sources.
- **The app won't open after a week**: a free Apple ID's apps last 7 days. Open the project in Xcode and press Run.
- **Mario has nothing to land on in your room**: look around the room for a moment so the headset scans it, or turn
  on Options › Room › Room mesh to see what it has.

## About the game

Super Mario 64, Mario and Nintendo 64 are trademarks of Nintendo. Mario 64 MR is a free, non-commercial fan project.
It is not affiliated with, endorsed or sponsored by Nintendo.

- **Nothing of Nintendo's is distributed here.** This repository contains none of the game's code or data, and no
  Nintendo artwork. The game is built on your own computer from your own copy's data and the community's public
  sources: the decompilation of the game (n64decomp/sm64), its PC port (sm64pc/sm64ex) and libsm64.
- **No ROMs are provided, and none will be.** Use a ROM you dumped from a cartridge you own. Please don't ask for
  ROMs, or share them, in this repository's issues.
- It is free and always will be: it isn't sold, and there are no donations or ads.

Mario 64 MR was created by [Lucas Martinic](https://lucasmartinic.com) ([original repository](https://github.com/lucas-martinic/mario64mr)).
The code written for Mario 64 MR in this repository is under the MIT license (`LICENSE`); the sources the tool
downloads keep their own terms. Mario's gloves are the shape of the gloves in Apple's sample code project "Animating
hand models in visionOS", under Apple's MIT license (`visionos/Mario64MR/Gloves/Gloves-LICENSE.txt`), and the
cartridge is the shape of [c4m5ron](https://sketchfab.com/c4m5ron)'s
["N64 Donkey Kong Cartridge"](https://sketchfab.com/3d-models/n64-donkey-kong-cartridge-f7ec965bce414bdd82c52c140b85ed5b),
under CC BY 4.0 (`visionos/Mario64MR/Cartridge/Cartridge-LICENSE.txt`). Drawing the game at the headset's frame
rate (`native/fullgame/interpolate_at.py`) and smoothing your pinches as you move the window or a diorama
(`visionos/Mario64MR/Renderer/OneEuroFilter.swift`) are adapted from [zlinoliver](https://github.com/zlinoliver)'s
[Mario 64 MR Vision](https://github.com/zlinoliver/mario64mr-vision), under its MIT license (in those files).

If you hold rights in something here and want it changed or removed, [open an issue](../../issues), and it will be
dealt with promptly.
