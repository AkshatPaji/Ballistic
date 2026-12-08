# Ballistic

A black-and-white arcade ping-pong game made with Godot.

## About

Control the player paddle, return the ball, and try to outscore the Tracker. Each paddle hit changes the score, and missing the ball gives the other side points. If either score drops below zero, the game ends. Press Space to start or restart.

## Controls

| Key | Action |
| --- | --- |
| Up Arrow | Move the player paddle up |
| Down Arrow | Move the player paddle down |
| Space | Start or restart the game |

## Scoring

| Event | Player score | Tracker score |
| --- | ---: | ---: |
| Player hits the ball | +2 | — |
| Tracker hits the ball | — | +1 |
| Player misses the ball | -3 | +5 |
| Tracker misses the ball | +5 | -2 |

When the ball is missed and neither score is negative, it returns from a corner after a short random delay. A negative score ends the round and shows the winner.

## Features

- Player paddle controls
- Tracker opponent that follows the ball
- Ball bounces at different angles depending on where it hits a paddle
- Score and game-over screen
- Random corner serves after a miss

## Planned Features

The game plan includes speed increases, smaller paddles, spikes, reversed controls, and spotlight mode. These are planned ideas and may change as development continues.

## Run the Game

1. Install [Godot](https://godotengine.org/).
2. Open `project.godot` in Godot.
3. Press **F5** to run the project.

## Assets and Credits

- Ball, paddle, and center-line sprites: custom made for this project.
- [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P) by CodeMan38.

## AI Usage

AI was used during development to help debug errors, suggest improvements to the paddle and ball behavior, and write parts of the project documentation. The game code and changes were reviewed and adjusted for this project. ye i m still learning so please dont reduce hours i beg u :)
