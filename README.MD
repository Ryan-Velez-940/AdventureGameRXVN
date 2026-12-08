# Adventure Game

A text adventure written in C# and built lesson by lesson (Lessons 1–10) for an object-oriented programming course. The player explores a dungeon, collects items, opens doors and a treasure chest, fights a Goblin, and avoids the Grue in the dark. The game is won by taking the Treasure.

## Requirements

- Git
- The .NET SDK that supports `net11.0` (.NET 11)

## Clone, build, test, and run

```cmd
git clone https://github.com/Ryan-Velez-940/AdventureGameRXVN.git
cd AdventureGameRXVN
dotnet build
dotnet test
dotnet run --project src/AdventureGame
```

`dotnet test` runs the xUnit suite in `tests/AdventureGame.Tests` (99 tests).

## Commands

Commands are not case sensitive.

| Command | Description |
| --- | --- |
| `GO <direction>` | Move through an exit: NORTH, SOUTH, EAST, or WEST |
| `LOOK` | Show the current room |
| `TAKE <item>` / `DROP <item>` | Pick up or drop an item |
| `USE <item> [ON <target>]` | Use a carried item (Lamp, Potion, Weapon) |
| `OPEN <object>` | Open a door or the treasure chest |
| `INTERACT <object>` | Interact with a mechanism (the Lever) |
| `INVENTORY` | Show what you are carrying |
| `QUIT` | End the game |

## Winning route

Enter these commands in a fresh game:

```text
GO EAST
TAKE LAMP
USE LAMP
GO NORTH
TAKE IRON KEY
GO SOUTH
OPEN IRON DOOR
GO EAST
TAKE WEAPON
INTERACT LEVER
GO NORTH
GO EAST
TAKE POTION
USE POTION
USE WEAPON ON GOBLIN
GO EAST
OPEN TREASURE CHEST
TAKE CHEST KEY
OPEN TREASURE CHEST
LOOK
TAKE TREASURE
```

The first `GO EAST` in the Workshop wounds you without moving you, and the Potion heals you. The Weapon then removes the Goblin so the exit is free.

## Other demonstration paths

Defeat and `QUIT` end the game, so each of these needs its own fresh run.

| Scenario | Commands |
| --- | --- |
| Unlocked, closed door (no key needed) | `GO WEST`, `OPEN WOODEN DOOR`, `GO WEST`, `LOOK`, `GO EAST` |
| Grue in the dark Archive | `GO EAST`, `GO NORTH`, `LOOK` |
| Safe retreat from the dark | `GO EAST`, `GO NORTH`, `GO SOUTH` |
| Lamp turned off and on in the dark | `GO EAST`, `TAKE LAMP`, `USE LAMP`, `GO NORTH`, `USE LAMP`, `USE LAMP` |
| Goblin defeat | Follow the winning route through `INTERACT LEVER`, then `GO NORTH`, `GO EAST`, `GO EAST` |
| Opening the chest is not victory | Open the chest, then `QUIT` without taking the Treasure |
| Voluntary quit | `QUIT` |

## Project structure

```text
AdventureGameRXVN/
├── src/AdventureGame/          Game source code
├── tests/AdventureGame.Tests/  xUnit tests
├── RTM.MD                      Requirement Traceability Matrix for the GDD
└── README.MD
```

## Object-oriented concepts

- **Encapsulation:** state has private setters and changes only through guarded methods (`Player.TryMove`, `Door.TryOpen`, `TreasureChest.TryOpen`, `Room.Connect`).
- **Inheritance:** `Lamp`, `Potion`, and `Weapon` inherit from `Item`.
- **Interfaces:** `ICommand`, `IOpenable`, and `IInteractable`.
- **Polymorphism:** `ICommand.Execute`, the virtual `Item.TryUse` with overrides, and `IOpenable.TryOpen` (a `Door` and a `TreasureChest` respond differently to OPEN).
- **Object identity:** the Treasure is one object that moves from the chest to the room to the player, and victory is derived from `Player.Carries(treasure)`.

## Requirement traceability

`RTM.MD` lists all 36 GDD requirements (AGB-FR, AGB-RULE, AGB-NFR) with their status and the tests or demonstrations that cover them.

## Development history

Each lesson was built on its own branch and committed as `Lesson NN: Implemented and Verified`. A final commit added the unlocked, closed Wooden Door and the Cellar.