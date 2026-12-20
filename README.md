# Doom

A Doom-like 3D game written from scratch in **C** with **SDL2**, using **raycasting**.
Team project built at 42 School, as the follow-up to [wolf3d](https://github.com/jsauron/wolf3d).

## Features

- Raycasting 3D engine with textured walls
- Enemies, keys, doors, posters and an exit to reach
- Weapon with shooting animation, health and game over screen
- Minimap
- Built-in **map editor**
- Custom **TGA image reader** to load textures and sprites
- Maps loaded from simple text files

## Built with

C · SDL2 (ttf, mixer, gfx, image) · Raycasting · [libft](https://github.com/jsauron/Libft)

## Installation

```sh
git clone https://github.com/jsauron/doom.git
cd doom
brew install sdl2 sdl2_ttf sdl2_mixer sdl2_gfx sdl2_image
make
```

## Usage

```sh
./Doom maps/map1
```

Three maps are included in `maps/`.

## Map format

The first line gives the map size (`width height`), then one digit per block:

| Value | Block |
|---|---|
| 0 | Empty |
| 1 | Wall |
| 2 | Enemy |
| 3 | Exit |
| 4 | Player spawn |
| 5 | Key |
| 6 | Door |
| 7 | Poster |

Example:

```
6 5
1 1 1 1 1 1
1 4 0 5 0 1
1 0 1 1 6 1
1 2 0 0 3 1
1 1 1 1 1 1
```

## License

[MIT](LICENSE)

## Authors

- [Jeanne Sauron](https://github.com/jsauron)
- [jfortin42](https://github.com/jfortin42)
- [Heidy Ben Yahia](https://github.com/Policonickolu)
