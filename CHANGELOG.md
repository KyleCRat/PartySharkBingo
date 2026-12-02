# Changelog

## [Unreleased]

### Changes
- Add Retail 12.1.7 to the supported versions and update the board scale control to LibPopupSlider 1.2.1.

### Fixes
- Announce bingo wins through the current Retail chat API when legacy chat functions are disabled.

## [12.1.5-18] - 2026-10-06

### Fixes
- Reset and shuffle newly added players' boards when adding them to an existing session. The session owner and joining players must both update for this behavior.

## [12.1.5-17] - 2026-10-06

- Updated for WoW 12.1.5.

### Changes
- Refresh the board and tile preview with new cell and marker artwork, a matching frame border, and extra spacing between tiles.
- Glow on hovered tiles and every completed winning pattern, including wins restored after a reload.

### Fixes
- Keep unchecked tiles cleared after reloading, and update winning highlights when marking, unmarking, resetting, or shuffling the board.
