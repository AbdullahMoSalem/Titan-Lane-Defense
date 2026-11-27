# Titan Lane Defense

A turn-based, lane-based tower-defense game written in Java with a JavaFX interface. Titans march down several lanes towards the walls; you spend resources on weapons for each lane and try to hold out as long as possible. The game ends when every lane's wall has fallen.

> Built as a university course project at the German University in Cairo.
> Team: [add teammates' names, or remove this line if it was solo work]

![Gameplay screenshot](screenshots/gameplay.png)
<!-- Add a real gameplay screenshot at screenshots/gameplay.png -->

## Features

- **Two difficulty modes**: Easy (3 lanes) and Hard (5 lanes). Each lane has its own wall and is defended independently.
- **Escalating battle phases**: the battle moves from *Early* to *Intense* at turn 15 and to *Grumbling* at turn 30. After that, the number of titans spawned per turn doubles every 5 turns.
- **Smart spawning**: new titans are sent to the lane with the lowest danger level, so pressure spreads across the board.
- **Resource economy**: defeating titans earns resources, which are spent in the Weapon Shop on lane-specific weapons. Your score is the total resources earned from kills.
- **4 titan types**, each with its own behaviour:

  | Titan | Behaviour |
  |---|---|
  | Pure Titan | Standard attacker |
  | Abnormal Titan | Attacks twice per turn |
  | Armored Titan | Takes only a quarter of incoming damage |
  | Colossal Titan | Speeds up every time it moves |

- **4 weapons**, each with a different targeting strategy:

  | Weapon | Targeting |
  |---|---|
  | Piercing Cannon | Hits the 5 closest titans in the lane |
  | Sniper Cannon | Hits the single closest titan |
  | Volley Spread Cannon | Hits every titan within a distance range |
  | Wall Trap | Hits a titan only once it has reached the wall |

## Design

The engine (`game.engine`) is separate from the UI (`game.gui`), so all game rules can be tested without the interface.

- `Battle` runs each turn: move titans → weapons attack → titans attack walls → spawn new titans → update lane danger levels → advance the phase.
- Lanes are kept in a `PriorityQueue` ordered by danger level; titans within a lane are ordered by distance from the wall.
- Weapons are created through a `WeaponFactory`, which checks resources and throws `InsufficientResourcesException` or `InvalidLaneException` for invalid purchases.
- Titan and weapon stats are loaded from `titans.csv` and `weapons.csv` by a `DataLoader`, so balancing changes don't require code changes.
- Shared behaviour is expressed through interfaces (`Attacker`, `Attackee`, `Mobil`).

```
src/game/
├── engine/
│   ├── Battle.java, BattlePhase.java
│   ├── base/        Wall
│   ├── lanes/       Lane
│   ├── titans/      Titan + 4 subclasses, TitanRegistry
│   ├── weapons/     Weapon + 4 subclasses, WeaponRegistry, factory/
│   ├── dataloader/  CSV loading
│   ├── interfaces/  Attacker, Attackee, Mobil
│   └── exceptions/  custom game exceptions
└── gui/
    └── Main.java    JavaFX scenes: title, mode select, instructions, battle, weapon shop, game over
```

## Running it

Requirements: Java 11+ and [JavaFX](https://openjfx.io/) (JavaFX is no longer bundled with the JDK).

**Eclipse** (the project includes Eclipse files): import the folder as an existing project, add the JavaFX SDK as a user library, and run `game.gui.Main`.

**Command line:**

```bash
javac --module-path /path/to/javafx-sdk/lib --add-modules javafx.controls -d bin $(find src -name "*.java" -not -path "*/tests/*")
cp src/*.png src/*.jpg bin/
java --module-path /path/to/javafx-sdk/lib --add-modules javafx.controls -cp bin game.gui.Main
```

Run it from the project root so `titans.csv` and `weapons.csv` are found.

## Tech

Java · JavaFX · object-oriented design (inheritance, polymorphism, interfaces, factory pattern) · custom exceptions · CSV data loading
