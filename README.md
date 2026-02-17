# Car Game

A simple lane-based car game built with Pygame. Dodge incoming vehicles, score points, and watch difficulty increase as you progress.

##Game Recoding - https://www.linkedin.com/posts/pratul21_gamedevelopment-python-pygame-ugcPost-7429423123885625344-w2kI?utm_source=share&utm_medium=member_desktop&rcm=ACoAADlNG10BQj0pxLpcWe83XwyIUX5FNjSwHYI

## Overview
- Three-lane road with moving lane markers
- Player car moves left/right between lanes
- Incoming vehicles spawn and scroll down
- Score increases when vehicles pass; speed increases every 5 points
- Game over on collision, with option to restart

## Setup
- Requirements:
  - Python 3.8+
  - Pygame
- Install dependencies:

```bash
pip install pygame
```

## Run
From the project folder:

```bash
python game.py
```

## Controls
- Left Arrow: Move to the lane on the left
- Right Arrow: Move to the lane on the right
- Y: Restart after game over
- N: Quit after game over

## Assets
Ensure these PNG assets are present in the project folder:
- car.png
- crash.png
- pickup.png
- semi_trailer.png
- taxi.png
- van.png

Other PNGs (e.g., backgrounds) are optional and not required for gameplay.

## License
This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
