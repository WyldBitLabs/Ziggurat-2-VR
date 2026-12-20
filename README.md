# Ziggurat 2 VR

**Unofficial OpenXR mod for [Ziggurat 2 on Steam](https://store.steampowered.com/app/1159560/Ziggurat_2/)** · Test build **0.1.12** · [Deutsch](README.de.md)

Keep your wand trained on the doorway while you look down a side passage. In the dungeon, you see the world in stereoscopic 3D, aim with your right hand and move your left hand independently. Point at a nearby amulet to compare it with the one you're wearing before you pick it up.

**[Download mod · Windows x64](https://github.com/WyldBitLabs/Ziggurat-2-VR/releases/tag/v0.1.12)** &nbsp; · &nbsp; [Installation](#installation) &nbsp; · &nbsp; [Controls](#controls)

| VR settings | Moving the minimap | Crosshair preview |
|:---:|:---:|:---:|
| [![Turning and HUD options](vr-menu.png)](vr-menu.png) | [![Minimap enlarged to 150%](hud-layout.png)](hud-layout.png) | [![A circle with an X](crosshair.png)](crosshair.png) |

*Menu previews from the Unity test project. The mod's settings are in German. Click any image to enlarge it.*

## Tested setup

- **Game** — Steam build `21683138` on 64-bit Windows, Direct3D 11.
- **Headset** — Meta Quest 3 with Touch controllers, Virtual Desktop and Virtual Desktop XR (VDXR) as the active OpenXR runtime.

Other headsets, controllers and runtimes are untested. This build uses a right-handed layout. The mod estimates shoulder and elbow positions from headset and controller tracking, so sleeve alignment can vary between weapons.

## Installation

1. Close the game. In Steam, right-click **Ziggurat 2** and choose **Manage → Browse local files**.
2. Download `Ziggurat2VR-0.1.12-Windows-x64.zip` from [Releases](https://github.com/WyldBitLabs/Ziggurat-2-VR/releases/tag/v0.1.12). Skip GitHub's automatic *Source code* archives.
3. Open `Spielordner` inside the ZIP and copy **its contents** into the game folder. You should see `winhttp.dll` next to `Ziggurat2.exe`.
4. Connect your headset, wake both controllers and start the game normally through Steam. Look straight ahead for a moment while the view centers.

**Already using BepInEx 5 x64?** Back up your plugins. If your loader is compatible, copy only the `Ziggurat2VR` folder from `Spielordner/BepInEx/plugins/` into your existing `BepInEx/plugins/` folder.

> **Seeing a flat screen at first?** The menus and dungeon intro play on a virtual screen. Point with the right controller and click with the right trigger. At the loading screen's **Continue** prompt, release the trigger and press it again, or press **A**. The view switches to stereoscopic 3D when you take control of your character.

## Controls

**L3** and **R3** mean clicking the left and right sticks.

| Input | In the dungeon |
|---|---|
| Left stick / L3 | Move relative to where you look / sprint |
| Right stick left or right | Turn |
| Right stick up or down | Cycle weapons |
| Right trigger / left trigger | Primary / secondary attack |
| Right grip | Open, pick up or interact with the highlighted object |
| A / B | Jump / dodge |
| X / Y | Character ability / amulet |
| Tap left grip | Open the pause menu for settings or quitting |
| Tap R3 | Toggle the floor map. **B** also closes it |
| Hold R3 | Show the full desktop view and HUD until released |
| Tap L3 + R3 together | Recenter the view |
| Hold L3 + R3 for 1.2 seconds | Open or close VR settings |

You can also hold **left grip** and press **X** for the map or **Y** to pause. In menus, use the left stick to select a row and change values. Press **A** to confirm or **B** to go back.

The VR HUD shows controller prompts for your amulet, dodge, ability and interactions. Tutorials and the desktop view may still show keyboard shortcuts.

## Make the HUD your own

Hold **L3 + R3** for **1.2 seconds**, then release both sticks. In a dungeon, this pauses the game. Changes are saved automatically.

- **Move the minimap.** Press **X** for **HUD anordnen**. The minimap is selected first. Use **+** to enlarge it, then point at its new center in the preview and pull the right trigger. You can move and resize 19 HUD elements individually (50–200%) or toggle six groups. The game may hide the minimap during combat.
- **Tune your aim.** Choose **Fadenkreuz** for a dot, cross, circled X, ring or ring with a dot. Pick a color and size, or turn the sight off. **Zielwinkel** adjusts the aiming angle separately.
- **Choose how you turn.** Under **Drehung**, choose **Snap Turn** (5–90°, default 30°) or **Stufenlos** for smooth turning (30–360°/s, default 120°/s).
- **Change the menu theme.** Press **Y** to cycle through graphite, midnight blue, forest green and black & white.

## Troubleshooting

| Symptom | What to try |
|---|---|
| The game only appears on the monitor | Check the active OpenXR runtime, connect the headset and press **F9** once to retry. |
| The dungeon stays flat after you can move | Close the pause menu and release **R3** and **F4**. |
| The view is too low or off-center | Look straight ahead and tap **L3 + R3** together or press **F8**. |
| The image is upside down | **F2** flips the menu screen. **F3** flips the entire headset image. |

For a bug report, include the game and mod versions, headset, runtime, what you were doing and the relevant lines from `BepInEx/LogOutput.log`. Remove personal paths before posting.

## Playing on a monitor

**F9** toggles VR. To start in desktop mode by default, close the game after the first launch and set `Enabled = false` under `[Start]` in `BepInEx/config/at.local.ziggurat2vr.cfg`. To unload the mod completely, move `BepInEx/plugins/Ziggurat2VR` outside the plugins folder while the game is closed.

## Credits

[Ziggurat 2](https://store.steampowered.com/app/1159560/Ziggurat_2/) is developed by Milkstone Studios. This is an independent fan project. The game is required and sold separately.

Thanks to [King-EJ](https://github.com/King-EJ) for the [Unity VR Mod Kit](https://github.com/King-EJ/UNITY-VR-MOD-KIT), Astien for the OpenXR bridge, and the [BepInEx](https://github.com/BepInEx/BepInEx) and [HarmonyX](https://github.com/BepInEx/HarmonyX) teams. Astien's bridge has its own terms for free, non-commercial distribution. See `OpenXR_bridge_LICENSE.txt` in the plugin folder.
