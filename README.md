# BombExpert

A Bomberman-style duel for the [TIC-80](https://tic80.com/) fantasy console: one player against the CPU, or two players on one keyboard.

## Features

- 1 Player mode (vs CPU) and 2 Player local multiplayer
- Matches: the first to win 3 rounds (adjustable) is the champion, with a rematch
- READY / GO countdown, pause menu (resume, restart round, main menu)
- A Matrix-style look: phosphor-green palette, digital rain, code walls, coat-and-shades players with a blue-pill and a red-pill glow
- Grid-based movement with smooth animation, destructible walls, screen shake and debris
- Power-ups hidden under the walls:
  - **B** (yellow): +1 bomb capacity
  - **P** (orange): +1 blast range
- A CPU opponent that hunts you down: it plans with the timing of every blast, never bombs without a way out, digs towards you and sets traps where you cannot escape
- Four map styles (classic, arena, maze, corridors)
- Settings kept between sessions: start bombs and power, speed, bomb timer, CPU speed, wall density, power-up chance, map style, rounds to win, music

## Controls

| Action | Player 1 (blue) | Player 2 (red) |
|--------|-----------------|----------------|
| Move | Arrow keys | W A S D |
| Place bomb | Space / Z | G |
| Pause | Backspace / X | Backspace |

Gamepad 1 and gamepad 2 work too. In the menus: Up / Down to choose, Space to select, Backspace to go back.

## Running the game

```bash
make build          # concatenate inc/ into bombexpert.lua (order: bombexpert.inc)
tic80 --fs=. bombexpert.lua
```

Other targets: `make run`, `make lint` (luacheck, errors mapped back to the `inc/` files), `make check`, `make web` (HTML export into `dist/web`), `make export`, `make docs` (ldoc).

## Source layout

The game follows the module layout of [Definitely not an Impostor](https://git.teletypegames.org/games/impostor): `inc/<layer>/<layer>.<name>.lua` files, concatenated in the order of `bombexpert.inc`. See `CLAUDE.md` for the architecture.

## Graphics

The sprites and tiles are indexed `.aseprite` files in `assets_src/`, made from the cart and edited in the
WarpEngine Toolbox's Paint (or Aseprite/LibreSprite). Each file knows its cart
(`inc/meta/meta.assets.lua`) and its first tile; *WarpEngine: Export Sprite* (or *Export All
Sprites*) writes its tiles back into the cart's section, and Paint warns first if those tiles
were changed in TIC-80 since the last export. The frames of a sprite lie side by side in the
bank (`spr(id + frame * width_in_tiles, …)`).

- `player_blue`, `player_red`, `bomb`, `breakable_wall`, `solid_wall`: the 8×8 sprites 256–260
  (`Config.sprites`)
- `block_a`, `block_b`: the two 16×16 tiles of `TILES` (1–2/17–18 and 3–4/19–20), not drawn by
  the game at the moment
- The files use the cart's own palette (`PALETTE`), not Sweetie 16.

## Credits

- **Author**: Zsolt Tasnadi
- **Powered by**: Claude
- **Sponsored by**: Zen Heads

## License

MIT License

---

Happy X-MAS!
