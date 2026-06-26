# Flappy Bird (Python / Pygame)

A simple Flappy Bird clone built with Python and Pygame. Control a plane, dodge obstacles, and try to beat your high score.

## Requirements

- Python 3.8 or higher
- Pygame

Install Pygame with:

```
pip install pygame
```

## How to Run

The game loads its images and sounds using relative paths, so you must run it from inside the `code` folder.

```
cd flappyBirds_PYTHON/code
python main.py
```

## How to Play

- Click anywhere in the game window to make the plane jump.
- Avoid hitting the obstacles or the ground.
- After a crash, click again to restart from the menu screen.
- Your score increases the longer you survive.

## Project Structure

```
flappyBirds_PYTHON/
├── code/
│   ├── main.py        # Game loop, window setup, scoring, collisions
│   ├── sprites.py      # Background, ground, plane, and obstacle classes
│   └── settings.py     # Window size and framerate constants
├── graphics/
│   ├── environment/    # Background and ground images
│   ├── font/            # Game font
│   ├── obstacles/      # Obstacle images
│   ├── plane/            # Plane animation frames
│   └── ui/                # Menu screen image
├── sounds/
│   ├── jump.wav         # Jump sound effect
│   └── music.wav       # Background music
└── README.md
```

## Notes

- Window size and framerate can be adjusted in `code/settings.py`.
- This project is based on the classic ClearCode Flappy Bird Pygame tutorial.
