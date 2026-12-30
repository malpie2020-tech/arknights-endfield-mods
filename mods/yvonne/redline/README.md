# Yvonne · Redline V12

[Download Redline V12 for EFMI](https://github.com/malpie2020-tech/arknights-endfield-mods/releases/download/yvonne-redline-v12/Redline-Yvonne-V12-EFMI.zip) · [Installation](../../../README.md#installation)

![Blender fit preview of the Redline outfit from the front and back](preview.png)

Yvonne wears a cropped leather jacket, utility belt, black and crimson stockings and short combat boots. A diamond emblem, red hair with a white streak and a red tail tip carry the team colors through her design. The package includes separate recolors for her weapon, drones and phone.

## V12 changes

The skin lighting mask now fades around the waist and lower back. The earlier neckline correction is included. The image above is a Blender preview. The waist adjustment has been checked on the mesh and still needs in-game confirmation.

## Options

Install on Yvonne’s default appearance. After extracting, check for `Redline Yvonne V12/mod.ini`. Press **F10** after making any of the following changes.

| To change | What to do |
| --- | --- |
| Keep only exact particle matches | Set `global $adaptive_fx = 0` in mod.ini |
| Turn off the extra particle passes | Set `global $redline_fx = 0` in mod.ini |
| Turn off a specific equipment recolor | Prefix the `IceGun`, `Drone` or `Phone` folder name with `DISABLED ` |

Some attacks can retain their original colors. Adaptive effects can also affect shared particles in combat. Disable the extra passes if they affect performance.
