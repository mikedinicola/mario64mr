# Installing Mario 64 MR on Apple Vision Pro

This is the Apple Vision Pro version of [Mario 64 MR](https://github.com/lucas-martinic/mario64mr) by Lucas Martinic. Super Mario 64 plays in a window in your room, and you can pick Mario up and set him down on your real furniture, or turn the level into a diorama on your table.

## Requirements

- An Apple silicon Mac with Xcode 26 or later and its visionOS platform (Xcode > Settings > Components)
- Xcode's command line tools, which provide `git`, `make`, `patch`, a C compiler and `python3`
- About 4 GB of free disk space and an internet connection
- Apple Vision Pro on visionOS 26.0 or later
- An Apple ID added to Xcode (a free developer account works; the app then stops opening after 7 days until you run it from Xcode again)
- A paired game controller (DualSense, Xbox or PlayStation VR2 Sense) or a keyboard
- Your own copy of Super Mario 64 (USA) for the Nintendo 64, and its ROM file (see Game files)

## Game files

You need to supply your own game files, legally obtained from a copy you own. This repository contains none.

- **What's required:** Super Mario 64 (USA) as a `.z64`, `.v64` or `.n64` file. Other regions, ROM hacks and patched files are refused.
- **Where it goes:** anywhere on your Mac. You pass its path to the build script.
- **How to check it:** this changes nothing and should print `SHA-1 matches`:

  ```
  python3 install_mario64mr.py "/path/to/your ROM.z64" --check
  ```

The build puts your game's files in `Mario64MRData/`, `Mario64MRData-work/` and `visionos/Build/`, and the finished app contains them too. Don't commit or share any of these.

## Build

Start from a checkout of this repository and run these in Terminal from its root. (The AVP Ports Index gives players a command that clones this repo at the exact commit it scanned, so these steps should work from any existing checkout.)

1. Find your 10-character team ID in **Xcode > Settings > Accounts**, and choose a bundle identifier of your own, such as `com.yourname.mario64mr`.
2. Build the game for visionOS:

   ```
   python3 install_mario64mr.py "/path/to/your ROM.z64" --visionos --team ABCDE12345 --bundle-id com.yourname.mario64mr
   ```

   The first run takes a while. It downloads the SM64 decompilation, sm64ex and libsm64 at pinned revisions, builds them, and opens `visionos/Mario64MR.xcodeproj` in Xcode.

After you update this repository, run step 2 again before you build in Xcode.

## Install on Apple Vision Pro

1. On the headset, open **Settings > General > Remote Devices**. In Xcode, open **Window > Devices and Simulators** and pair it.
2. Turn on Developer Mode in **Settings > Privacy & Security** on the headset. It restarts.
3. In Xcode, choose your Vision Pro as the run destination and press **Run**.
4. If the headset says the developer isn't trusted, trust your Apple ID in **Settings > General > VPN & Device Management**, then press **Run** again.
5. Allow hand tracking and world sensing when asked, so your hands work and Mario can stand on your furniture.

## Controls and known issues

- The game opens in a window in your room. Press the Digital Crown to go to a flat window, and **Open a window into the game** there to come back.
- **Take Mario out:** pinch him, carry him out of the window and let go.
- **Diorama:** hold the window low over a table and let go above the glowing circle.
- **Controller:** on a DualSense, Cross is A, Square or Circle is B, L2 is Z, R2 is R and the right stick is the C buttons.
- **Options:** pause, then press R.
- If Mario has nothing to land on, look around the room so the headset can scan it.
- The flying and swimming characters aren't playable yet.

The [README](README.md) covers every mode, option and controller layout.
