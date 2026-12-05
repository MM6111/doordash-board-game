# DooRDasH

**Scare vs Laugh Touchdown**: a turn-based, two-player board game in Java, adapted from Snakes and Ladders and themed on *Monsters, Inc.* A four-person team project for CSEN 401 at the German University in Cairo, Spring 2026.

**[Case study](https://mm6111.github.io/projects/doordash/) · [Play it in the browser](https://mm6111.github.io/projects/doordash/play/) · [How to play](https://mm6111.github.io/projects/doordash/#how-to-play)**

Java · OOP · JavaFX · Maven

![The DooRDasH JavaFX game screen: the 10 by 10 board, character panels with energy bars, dice and power-up controls, and the action log.](https://github.com/MM6111/doordash-board-game/raw/main/docs/gameplay.png)

## Gameplay

Each player picks a side, Scarer or Laugher, and gets a random monster from it. Two monsters race up a 100-cell zigzag board: doors give or take energy, conveyor belts carry you forward, contamination socks send you back, cards and power-ups change the race, and the six other monsters on the board come into play when someone lands on their cell. The first to end a turn on **cell 99, Boo's Door, with at least 1,000 energy** wins. The [case study](https://mm6111.github.io/projects/doordash/#how-to-play) explains every cell, monster type and card, with a drawing of the board.

## Classes and hierarchies

The game models monsters, cards and board cells as separate class families. Shared state and behaviour live in the base classes; each subclass defines only what makes it different.

| Class family | Specialized classes | Responsibility |
| --- | --- | --- |
| [`Monster`](https://github.com/MM6111/doordash-board-game/blob/main/src/game/engine/monsters/Monster.java) | `Dasher`, `Dynamo`, `MultiTasker`, `Schemer` | Character state, movement, energy and power-ups |
| [`Card`](https://github.com/MM6111/doordash-board-game/blob/main/src/game/engine/cards/Card.java) | `SwapperCard`, `EnergyStealCard`, `StartOverCard`, `ShieldCard`, `ConfusionCard` | One action each, through a shared `performAction` |
| [`Cell`](https://github.com/MM6111/doordash-board-game/blob/main/src/game/engine/cells/Cell.java) | `DoorCell`, `MonsterCell`, `CardCell` and transport cells | A landing effect each, through a shared `onLand` |

`Monster` and `Card` are abstract. `TransportCell` specializes further into `ConveyorBelt` and `ContaminationSock`, and the `CanisterModifier` interface gives energy-changing effects one contract. Because every cell answers `onLand`, the board never needs to know which kind of cell it is dealing with.

## The game engine

- **`Game`** runs player setup, turns, power-ups and the win condition.
- **`Board`** handles the grid, movement, the card pile and cell effects.
- **`DataLoader`** reads characters, cards and cells from CSV files.
- **Custom exceptions** cover invalid moves, too little energy and malformed data.

The engine has no JavaFX dependency, so its rules are tested on their own: JUnit tests check movement, energy changes, card effects and invalid actions, and the build runs on Windows, macOS and Linux.

## The JavaFX interface

A menu to pick Scarer or Laugher, the 10 × 10 board with animated movement, character panels with energy bars, dice and power-up controls, a turn indicator, a log of every action, and a victory screen. [`GameView`](https://github.com/MM6111/doordash-board-game/blob/main/src/game/view/GameView.java) builds the layouts and effects; [`GameController`](https://github.com/MM6111/doordash-board-game/blob/main/src/game/controller/GameController.java) handles input, calls the engine and updates the view.

## Run it

Install [JDK 21](https://adoptium.net/temurin/releases/?version=21), download this repository (**Code → Download ZIP**) and extract it. From the folder that contains `pom.xml`:

```sh
# Windows
.\mvnw.cmd javafx:run

# macOS or Linux
sh ./mvnw javafx:run
```

The Maven Wrapper downloads Maven and JavaFX on the first run. Keep the three CSV files in the project root; they hold the game data. To run the tests, use `clean verify` in place of `javafx:run`.

No Java? The [browser version](https://mm6111.github.io/projects/doordash/play/) is the same game: its engine is a line-by-line JavaScript port of these classes, checked against this Java engine over 3,000 complete games.

## About this fork

This is my copy of the team repository, [Adam-Ahmed1/doordash-board-game](https://github.com/Adam-Ahmed1/doordash-board-game), and it stays in sync with it automatically.

An educational project inspired by *Monsters, Inc.* Characters and images belong to their owners.

Mohamed Mostafa Hassan · [Portfolio](https://mm6111.github.io) · [LinkedIn](https://www.linkedin.com/in/mm611)
