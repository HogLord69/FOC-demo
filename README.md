<img src="foc_icon.png" width="96" align="right" alt="Fallout: Redwell icon">

# Fallout: Redwell demo

Fallout: Redwell is a Fallout 2 mod set in West Texas. This demo covers its first two places:

- **Redwell**, the colony you arrive in, and the ruins down the road.
- **Clairemont**, the first town you're sent to.

The demo ends once you're back at Redwell from Clairemont. A box tells you so, and you can keep playing both places after that.

Fallout 2's own movies are not in this build. The mod's own intro plays when you start a new game; Esc skips it.

## Download and play

1. Download **Fallout-Redwell-Demo-2026-12-16.zip** from [demo 0.8](../../releases/tag/v0.8-demo) (about 900 MB).
2. Unzip the whole folder anywhere. It doesn't need installing.
3. Run **Create Desktop Shortcut.bat** once for a desktop shortcut, or start **PLAY FOC.bat** (or `fallout2-ce.exe`) in the folder.
4. Start a new game. Saves from the earlier demos are not meant for this one.

It fills the screen, at 1920x1080 fitted to your own. To change that, edit `fallout2.cfg` in the folder: under `[screen]`, `resolution_x` and `resolution_y` are the size, and `windowed=1` runs it in a window.

Saves go in `data\SAVEGAME` inside the folder.

## Conveniences in this build

Each is a line in `[Misc]` of `ddraw.ini`; set it to 0 to turn it off.

- Out of combat you walk through unlocked doors, and someone standing in your way steps aside.
- The music carries on when the next map plays the same track.
- The save and load screens open on your newest save.
- Seven buttons beside the item lists show one kind of item each (keys 1 to 7 work your own list).
- The map scrolls smoothly, and zooms in and out with the mouse wheel or Page Up and Page Down (End goes back to normal).
- The Multidex at the right end of the bar shows the minimap or your skills.

The game runs at 115% speed (`[Speed]` in `ddraw.ini`), and the Combat Speed slider on the options screen sets how fast combat runs.

If it crashes it writes `crash.log` in its folder. Please send that along with what you were doing.

## What's in the download

A complete Fallout 2 folder with the Restoration Project (RPU 2.4.33) and Fallout: Redwell on top, run by the mod's own build of the Fallout 2 Community Edition fork. This repository holds only this page, the icon and the shortcut maker; the game itself is the release download.

The earlier demos are still on the [releases page](../../releases): 0.7, 0.5 (the first Community Edition build) and 0.4 (sfall and the Hi-Res Patch). They cover the same two places.

This is a test build, and it isn't finished.
