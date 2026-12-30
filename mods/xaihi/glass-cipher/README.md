# Xaihi · Glass Cipher V11

[Download V11 ZIP](https://github.com/malpie2020-tech/arknights-endfield-mods/releases/download/xaihi-glass-cipher-v11/Xaihi-Glass-Cipher-11-EFMI.zip) · [Catalog](../../../README.md)

Glass Cipher gives Xaihi a black, deep violet and white spy suit with silver trim. The wings sweep slowly above a jointed mechanical tail. Violet tattoos light up across her back, with matching lights on the visor and braid clasp. Her hair fades from white to violet.

![Blender preview showing the front and back of Xaihi’s Glass Cipher outfit](preview.png)

*Blender preview. In-game lighting varies.*

## Installation

Use Xaihi’s standard appearance with EFMI through XXMI Launcher. Install RabbitFX for Endfield 2.8 for the glow effects.

1. Move other Xaihi outfits and older Glass Cipher folders out of `EFMI/Mods/`.
2. Extract the ZIP into `EFMI/Mods/`. Check that `EFMI/Mods/Xaihi Glass Cipher 11/mod.ini` exists.
3. Launch through XXMI or press **F10** to reload.

To uninstall, move the Glass Cipher folder out of Mods and reload.

## Controls

Edit `mod.ini` and press **F10**. Switches use `1` for on and `0` for off.

| Setting | Effect |
| --- | --- |
| `$signal` | All RabbitFX lights on the outfit |
| `$signal_brightness` | Overall brightness, default `6.5` |
| `$suit_fx` | Back tattoos and suit lighting |
| `$wing_motion` | Wing movement, independent of the lights |
| `$wing_fx`, `$tail_fx` | Wing and tail lights |
| `$visor_fx`, `$clasp_fx`, `$vault_fx` | Visor, braid clasp and thigh scanner lights |
| `$staff` | Matching field staff colors |

## Equipment and motion

The staff recolor targets the field weapon shown in the capture used to build this mod. Menu models, other weapons and some distance variants may keep their original colors. Identical equipment can share the tint while Xaihi is visible. Set `$staff = 0` if you use a separate weapon mod. The mechanical tail uses the original cloth rig, so tight turns and attacks can bring it close to her legs or weapon.

## ZIP verification

SHA-256 `d6fceffa84afe3f199b5ec825ae69e60468d429c7c664ecd7de00b2df36a2787`
