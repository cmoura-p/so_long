# so_long

*42 Porto — Common Core | Rank 02*

## Description

so_long is a 2D graphical game developed in C using the MiniLibX graphics library.

The player navigates through a tile-based map, collects all available items and reaches the exit to complete the game.

The project combines graphical programming, event handling, map parsing, recursive path validation and dynamic memory management.

## Learning Objectives

- Introduction to graphical programming.
- Event-driven programming.
- Keyboard and window event handling.
- Two-dimensional arrays and coordinate systems.
- Recursive algorithms and flood fill.
- Map parsing and validation.
- Game state management.
- Graphical resource and memory management.

## Technologies

- C
- MiniLibX
- X11 / Xext
- Makefile
- Linux / UNIX
- Git

## Game Rules

- The player moves horizontally and vertically.
- Walls block player movement.
- All collectibles must be collected before completing the game.
- The number of valid movements is displayed in the terminal.
- The game ends when the player reaches the exit after collecting all items.

### Controls

| Key | Action |
|---|---|
| `W` / Up Arrow | Move up |
| `A` / Left Arrow | Move left |
| `S` / Down Arrow | Move down |
| `D` / Right Arrow | Move right |
| `ESC` | Close the game |

The game can also be closed using the window close button.

## Map Format

Maps are loaded from `.ber` files using the following characters:

| Character | Description |
|---|---|
| `0` | Empty space |
| `1` | Wall |
| `C` | Collectible |
| `E` | Exit |
| `P` | Player starting position |

Example:

```text
1111111
1P000C1
1010101
1C000E1
1111111
```

### Map Validation

Before initializing the graphical environment, the program validates:

- File extension.
- Map dimensions and rectangular shape.
- Enclosing walls.
- Authorized map characters.
- Exactly one player starting position.
- Exactly one exit.
- At least one collectible.
- Accessibility of all collectibles and the exit.

Invalid maps are rejected before the game starts.

## Implementation

### Recursive Path Validation

The implementation uses a recursive flood-fill approach to verify that the map is playable.

Unlike a traversal starting from the player, this implementation searches for a path from each collectible and the exit back to the player's starting position.

The validation process consists of:

1. Creating a temporary copy of the original map.
2. Locating a collectible or the exit.
3. Recursively exploring adjacent cells in four directions.
4. Rejecting walls and coordinates outside the map boundaries.
5. Marking visited cells to prevent repeated exploration.
6. Checking whether the player's starting position can be reached.
7. Recreating the temporary map before validating the next element.

This approach preserves the original map while independently validating each required destination.

### Graphical Rendering

The game uses MiniLibX to create a window and render the map using 32 × 32 pixel tiles.

Graphical assets are loaded from XPM files representing:

- Walls.
- Floor.
- Player.
- Collectibles.
- Exit.

The window dimensions are calculated from the map's rows and columns.

The map is rendered again after each valid player movement.

### Game State Management

The implementation separates its main data into three structures:

| Structure | Responsibility |
|---|---|
| `t_map` | Map dimensions, player coordinates, collectibles and movement counter |
| `t_sprites` | Graphical assets |
| `t_data` | MiniLibX context, window and overall game state |

### Event Handling

MiniLibX event hooks manage keyboard input, window events and the main game loop.

The movement function handles wall collisions, collectible acquisition, player coordinates, movement counting and game completion.

## Project Structure

| File / Directory | Responsibility |
|---|---|
| `main.c` | Program initialization and execution |
| `starting.c` | Map loading and data initialization |
| `board_invalid.c` | Map validation workflow |
| `checking.c` | Wall and map content validation |
| `flowing.c` | Recursive path validation |
| `loading_map.c` | Sprite loading and graphical rendering |
| `play_game.c` | Event handling and game mechanics |
| `ending.c` | Resource cleanup |
| `utils.c` | Map element initialization |
| `so_long.h` | Data structures and function prototypes |
| `libft/` | Custom utility library, including ft_printf and get_next_line |
| `maps/` | Game maps and validation test cases |
| `sprites/` | XPM graphical assets |
| `Makefile` | Build automation |

## Compilation

Clone the repository:

```bash
git clone https://github.com/cmoura-p/so_long.git
cd so_long
```

### Dependencies

The project requires MiniLibX for Linux and the X11 development libraries.

On Debian or Ubuntu:

```bash
sudo apt install build-essential libx11-dev libxext-dev zlib1g-dev
```

The MiniLibX library must be available in the `minilibx-linux/` directory at the root of the project.
You can clone it from:

```bash
git clone https://github.com/42Paris/minilibx-linux.git
```

Compile the project:

```bash
make
```

The resulting executable is `so_long`.

The Makefile also builds the required Libft and MiniLibX libraries.

### Makefile Commands

| Command | Description |
|---|---|
| `make` | Compile the project |
| `make clean` | Remove object files |
| `make fclean` | Remove build artifacts and executable |
| `make re` | Recompile the project |

The project is compiled with `-Wall -Wextra -Werror -g`.

## Usage

Run the game from the project root using one of the provided maps:

```bash
./so_long maps/valid_map/valid1.ber
```

A graphical environment with X11 support is required.

## Testing

The repository includes valid and invalid maps for testing the map validation process.

### Valid Maps

Located in `maps/valid_map/`, these files cover different map dimensions and layouts.

### Invalid Maps

Located in `maps/invalid_map/`, these files cover scenarios such as:

- Empty files.
- Missing walls.
- Non-rectangular maps.
- Invalid characters.
- Missing or duplicate players and exits.
- Missing collectibles.
- Inaccessible collectibles and exits.

Example:

```bash
./so_long maps/invalid_map/no_exit_path.ber
```

The program is expected to reject the invalid map.

## Author

[cmoura-p](https://github.com/cmoura-p) — 42 Porto

Developed as part of the 42 Common Core curriculum.
