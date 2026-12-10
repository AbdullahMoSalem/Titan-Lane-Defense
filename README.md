# Attack on Titan: Utopia (Original Version)

A turn-based, lane-based tower-defense game written in Java with a JavaFX interface, themed on *Attack on Titan*. Titans march down the lanes toward the walls; you spend resources on weapons for each lane and try to hold out as long as possible. The game ends when every wall has fallen.

> Built as a university course project at the German University in Cairo.
> This is the **original version** of the game, kept as it was submitted (plus one UI fix, see below).
> A remastered version with original artwork is available as [Titan Lane Defense](https://github.com/AbdullahMoSalem/Titan-Lane-Defense-Remastered).

## Screenshots

| Title screen | Difficulty select |
|---|---|
| ![Title screen](screenshots/title.jpg) | ![Difficulty select](screenshots/difficulty.jpg) |
| **Instructions** | **Battle start (Hard mode)** |
| ![Instructions](screenshots/instructions.jpg) | ![Battle start](screenshots/battle_start.jpg) |
| **Weapon shop** | **Mid-battle** |
| ![Weapon shop](screenshots/weapon_shop.jpg) | ![Battle](screenshots/battle.jpg) |
| **Game over** | |
| ![Game over](screenshots/game_over.jpg) | |

## How to play

1. **Start Game** on the title screen, then pick **Easy** (3 lanes) or **Hard** (5 lanes).
2. Read the instructions and press **X** to start the battle.
3. Each turn, either:
   - **Pass Turn** (▶) to let the titans advance and your weapons fire, or
   - open the **Weapon Shop**, buy a weapon and choose a lane for it. Buying a weapon also uses up the turn.
4. The side panel shows your score, turn, battle phase, resources, and each lane's danger level and wall health.
5. When a wall falls, its lane is lost. When every lane is lost, it's game over, and your score is the total resources you earned.

## Features

- **Two difficulty modes**: Easy (3 lanes) and Hard (5 lanes). Each lane has its own wall and is defended independently.
- **Escalating battle phases**: the battle moves from *Early* to *Intense* at turn 15 and to *Grumbling* at turn 30. After that, the number of titans spawned per turn doubles every 5 turns.
- **Smart spawning**: new titans go to the lane with the lowest danger level, so pressure spreads across the board.
- **Resource economy**: defeating titans earns resources, which you spend in the Weapon Shop on lane-specific weapons.
- **4 titan types**, each with its own behaviour:

  | Titan | Behaviour |
  |---|---|
  | Pure Titan | Standard attacker |
  | Abnormal Titan | Attacks twice per turn |
  | Armored Titan | Takes only a quarter of incoming damage |
  | Colossal Titan | Speeds up every time it moves |

- **4 weapons**, each with a different targeting strategy:

  | Weapon | Type | Price | Targeting |
  |---|---|---|---|
  | Anti-Titan Shell | Piercing Cannon | 25 | Hits the 5 closest titans in the lane |
  | Long Range Spear | Sniper Cannon | 25 | Hits the single closest titan |
  | Wall Spread Cannon | Volley Spread Cannon | 100 | Hits every titan within a distance range |
  | Proximity Trap | Wall Trap | 75 | Hits a titan only once it has reached the wall |

## UI fix in this version

In the submitted version, buying a weapon played a turn in the game logic, but the battlefield and side panel only redrew after pressing **Pass Turn**. Now the battlefield redraws right after every purchase:
- The redraw code is shared between Pass Turn and the weapon shop (`refreshBattlefield` in `Main.java`).
- If a purchase turn ends the game, the Game Over screen shows straight away.

## Design

The engine (`game.engine`) is separate from the UI (`game.gui`), so the game rules don't depend on the interface.

- `Battle` runs each turn: move titans → weapons attack → titans attack walls → spawn new titans → update lane danger levels → advance the phase.
- Lanes are kept in a `PriorityQueue` ordered by danger level; titans in a lane are ordered by distance from the wall.
- Weapons are created through a `WeaponFactory`, which checks resources and throws `InsufficientResourcesException` or `InvalidLaneException` for invalid purchases.
- Titan and weapon stats are loaded from `titans.csv` and `weapons.csv` by a `DataLoader`, so balancing changes need no code changes.
- Shared behaviour is expressed through interfaces (`Attacker`, `Attackee`, `Mobil`).

```
src/
├── game/
│   ├── engine/
│   │   ├── Battle.java, BattlePhase.java
│   │   ├── base/        Wall
│   │   ├── lanes/       Lane
│   │   ├── titans/      Titan + 4 subclasses, TitanRegistry
│   │   ├── weapons/     Weapon + 4 subclasses, WeaponRegistry, factory/
│   │   ├── dataloader/  CSV loading
│   │   ├── interfaces/  Attacker, Attackee, Mobil
│   │   └── exceptions/  custom game exceptions
│   ├── gui/
│   │   └── Main.java    JavaFX scenes: title, mode select, instructions, battle, weapon shop, game over
│   └── tests/           course test suites
└── *.png, *.jpg         game artwork
```

## Running it

Requirements: Java 11+ and the [JavaFX SDK](https://gluonhq.com/products/javafx/) matching your Java version and CPU. On Apple Silicon Macs, use the **macOS aarch64** SDK.

**Eclipse:** import the folder as an existing project, add the JavaFX SDK as a user library, and run `game.gui.Main`.

**Command line**, from the project root:

```bash
mkdir -p bin
javac --module-path /path/to/javafx-sdk/lib --add-modules javafx.controls -d bin $(find src -name "*.java" -not -path "*/tests/*")
cp src/*.png src/*.jpg bin/
java --module-path /path/to/javafx-sdk/lib --add-modules javafx.controls -cp bin game.gui.Main
```

Run it from the project root so `titans.csv` and `weapons.csv` are found.

## Credits

*Attack on Titan* and its characters belong to Hajime Isayama, Kodansha and the anime's producers. The title-screen artwork and titan images used in this version come from the series and are used here only for a non-commercial student project.

## Tech

Java · JavaFX · object-oriented design (inheritance, polymorphism, interfaces, factory pattern) · custom exceptions · CSV data loading
