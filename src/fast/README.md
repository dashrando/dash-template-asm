# Fast Mode Patches
These patches are used to speed up gameplay in [Map Randomizer](https://github.com/blkerby/MapRandomizer). We are using [bip](https://github.com/MassHesteria/bip) to determine if the IPS files can be safely applied to a dash ROM.

## Applying the following patches required updates to ensure specific sections of the ROM are unmodified:
- `fast_doors.ips` - `$80D100-$80D140`, `$82FD80-$82FE00`
- `fast_pause_menu.ips` - `$80D02F-$80D0FF`
- `fast_reload.ips` - `$80D310-$80D330`, `$82FE70-$82FE80`, `$859880-$859980`

## The following did not require updates to be patched into a dash ROM:
- `elevator_speed.ips`
- `fast_big_boy_cutscene.ips`
- `fast_mother_brain_cutscene.ips`
- `fast_saves.ips`
