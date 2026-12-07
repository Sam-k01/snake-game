# snake-game

Classic Snake in the browser, built with plain HTML, CSS and JavaScript. No build step, no dependencies.

## Run it

1. Clone or download this repository.
2. Open index.html in any modern browser.

The game starts as soon as you press an arrow key.

## How to play

- Arrow keys or WASD move the snake.
- Eat the red food to grow and score a point.
- Hitting a wall or yourself ends the game.
- Press Space or Enter, or click Restart, to play again.

## How it works

- Everything is in index.html: markup, styles and game logic.
- The board is a 400x400 canvas drawn as a 20x20 grid of 20 px cells.
- A timer advances the snake one cell every 110 ms.
- Reversals are ignored, so pressing the opposite direction cannot end the run.
- Score and best score are tracked on the page until you reload.
