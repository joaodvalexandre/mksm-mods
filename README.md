# mksm-mods

A backup of community mods for MKSM (PS2, PAL `SLES-53524`), kept in this repository's releases so that they
stay available if their original links go away. The [Wu Shi Recomp](https://github.com/joaodvalexandre/wushi-recomp)
launcher downloads the texture pack from here.

## Releases

| File | What |
|---|---|
| `HDTextures.p1.zip`, `HDTextures.p2.zip` | the HD texture pack, split in two halves (1443 textures each, 2886 in all, every one at 4x the original size); unpack both into the same folder |
| `MKSMHook.zip` | MKSMHook (free camera, game modes, enemy spawner and more): its ELF file only, loaded on PS2 or in PCSX2 the way its own page describes |

## Installing the texture pack

- **Wu Shi Recomp**: the launcher's Mods page, "Download the HD pack", downloads both halves and unpacks them into
  `Packs\replacements`.
- **PCSX2**: unpack both zips into `textures\SLES-53524\replacements` in PCSX2's folder, then turn on "Load Textures"
  in the graphics settings (Texture Replacement).

## Credits

- **TheSampaio** ([GBAtemp profile](https://gbatemp.net/members/thesampaio.671890/)) made the HD texture pack.
- **[ermaccer](https://github.com/ermaccer)** made [MKSMHook](https://github.com/ermaccer/MKSMHook).

All rights to these works remain with their authors; this repository only mirrors them.
