# Last Rite · Blood Moon — Agent Nocturne V4

[Download V4 for EFMI](https://github.com/malpie2020-tech/arknights-endfield-mods/releases/download/last-rite-nocturne-v4/LastRite-Nocturne-V4-EFMI.zip) · [Installation guide](../../../README.md#installation)

![Blender preview of Last Rite from the front and back, with details of the face, utility belt and Khravengger](preview.png)

Last Rite wears a black and crimson field suit with a crescent clasp, a radio and three spare power cells. Her pale hair and slate tail fade to garnet. Khravengger has an ivory blade with soft crimson edges, and the attack trails and ice effects use white and red light.

The preview is a Blender render. Lighting and highlights can vary in game.

## Installation

1. Use Last Rite’s **standard appearance** and select EFMI in XXMI Launcher. V4 requires no EFF installation.
2. Disable other Last Rite outfits and Khravengger replacements. Move earlier Nocturne versions outside the active Mods folder.
3. Extract the ZIP into `XXMI Launcher/EFMI/Mods/`. Check that `Last Rite - Blood Moon Nocturne 04/mod.ini` sits directly inside the outfit folder.
4. Launch the game through XXMI or press **F10** to reload. To uninstall, move the outfit folder out of Mods and reload.

## Options

Edit `Frost/gear.ini` in the outfit folder. Change one setting at a time and press **F10**. Restore a setting to `1` to turn the feature back on.

| To change | Setting |
| --- | --- |
| Keep the original attack effects | `global $attack_fx = 0` |
| Reduce GPU work by skipping secondary ice effects | `global $ice_detail = 0` |
| Keep the original mist and vapor | `global $mist = 0` |
| Keep the original field weapon | `global $blade = 0` |
| Disable the extra correction for blue light on the blade | `global $blade_light = 0` |

## Coverage

The weapon colors target Khravengger in the field. Menu models, other refinements, skills and ultimate effects may retain some original colors. One secondary shard effect uses filters from Redline Yvonne V13 when present. Without those filters, that layer may stay blue. The outfit works independently.

## Credits

[MurakumoMFF’s Last Rite Restrained & Unleashed](https://gamebanana.com/mods/764220) inspired the palette. V4 uses new texture work on the original game assets. The characters, models and source textures belong to their respective owners.
