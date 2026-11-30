# Cub3D - 3D Rendering Engine

## Overview

3D rendering engine implemented in pure C as part of the "Cub3D" project at 42 School. Reads map files and displays a real-time 3D view from a player's position within the map using raycasting algorithm (similar to Wolfenstein 3D).

## Features

- Map file parsing (.cub format)
- Strict validation of map formats
- Real-time 3D rendering with raycasting
- Texture mapping for North, South, East, West walls plus floor/ceiling
- Player movement with collision detection
- Keyboard controls (WASD + arrow keys)
- Minimal HUD display

## Technical Constraints

| Constraint | Value |
|------------|-------|
| Graphics library | MiniLibX only |
| Language | Pure C (no C++) |
| Rendering | Real-time raycasting |
| Performance | 60 FPS minimum on standard maps |

## Build Instructions

```bash
make          # Compile the program with dependencies
make clean    # Remove object files (*.o)
make fclean   # Remove all generated files and binaries
make re       # Clean and rebuild
```

### Debug Mode

For debugging:

```bash
make debug    # Compile with debugging symbols and run tests
```

Usage:
```bash
./cub3d map.cub
```

## Map File Format

The `.cub` file must follow this structure:

```
C 100 149 100       # Ceiling color (RGB)
F 100 149 100       # Floor color (RGB)
N path/to/north.tga # North wall texture
S path/to/south.tga # South wall texture
E path/to/east.tga  # East wall texture
W path/to/west.tga  # West wall texture
X                   # Map data starts here
```

## Project Statistics

| Metric | Value |
|--------|-------|
| Lines of code | ~2000+ |
| Source files | 15+ (.c and .h) |
| Development time | 14 days intensive |
| Algorithm complexity | Raycasting, texture mapping |

## Academic Context

Major project from the "Graphics" module at 42 School. Evaluates ability to implement a complex graphics engine in pure C with attention to performance and rendering quality.

## Dependencies

- MiniLibX (Linux version)
- Make build system
- cc compiler

## Links

- [42 School](https://www.42network.org/)
- [My GitHub](https://github.com/Nicollito)
- [LinkedIn Profile](https://www.linkedin.com/in/nicolas-madelaine-7211b22b2/)
