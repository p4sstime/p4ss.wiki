## Additions
- Added cvar `tf_selfblast_resist_on_enemy_hit` for controlling how much the self-blast resistance attribute is nerfed when hitting an enemy at the same time.
- Added cvar `tf_chat_particle` for controlling whether to show an text icon above playermodels when someone is typing or not.
- Changed cvar `tf_viewmodels_offset_override` to no longer be depended on `sv_cheats 1`.

## Removals
- Removed the blur overlay when stealing the ball
- Removed `+CRIT` popup when goaling as it is now disabled.

## Fixes
- Fixed waiting for the ball to respawn when the round will go to stalemate anyways.
- Fixed caber not getting refilled with impulse 101