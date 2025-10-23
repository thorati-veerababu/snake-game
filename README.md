# Snake Game Docker

## Build and Run

```bash
docker build -t snake-game .
docker run -e DISPLAY=$DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix snake-game
```

Or use docker-compose:
```bash
docker-compose up --build
```

## Controls
- Arrow keys to move
- Game ends on collision with walls or self