# MathKingdom2D



## Overview

Math Kingdom is a 2D educational puzzle-platformer developed in Unity using C#. The game combines traditional platforming mechanics with mathematical challenges, requiring players to use arithmetic, logical thinking, timing, and strategic decision-making.

Unlike traditional platformers, where collecting every item is beneficial, Math Kingdom requires players to carefully select numbers to reach an exact target sum and unlock the exit gate before time runs out.

## Story

The kingdom was once protected by magical Number Gates that maintained balance throughout the world. However, a mysterious storm disrupted the gates and scattered their numerical energy across the kingdom.

The player takes the role of a young adventurer who must restore the gates by collecting the correct combinations of numbers, overcoming obstacles, and exploring different regions of the kingdom.

## Gameplay

The main objective is to collect numbers that add up to the required target sum and reach the exit gate.

The player must:

- Navigate platforms and obstacles.
- Collect the correct combination of numbers.
- Avoid unnecessary number pickups.
- Reach the exact target sum.
- Avoid moving hazards.
- Complete the level before the timer expires.
- Reach the exit gate successfully.

The game combines mathematical problem-solving with physical movement, encouraging players to think before acting.

## Controls

| Action | Control |
|---|---|
| Move left | A / Left Arrow |
| Move right | D / Right Arrow |
| Jump | Space |
| Restart level | Retry button |
| Return to menu | Level Menu button |
| Increase movement speed | Faster (+) |
| Decrease movement speed | Slower (-) |

On-screen movement controls are also available.

## Opening Sequence and Tutorial

The opening sequence introduces the kingdom's backstory and explains the player's objective.

The tutorial teaches the fundamental mechanics through interactive gameplay rather than lengthy instructions.

It introduces:

- Player movement.
- Jumping between platforms.
- Number collection.
- Target sum calculation.
- Gate activation.
- Level completion.

Animated guidance indicators help direct the player's attention toward important objects and objectives.

The tutorial provides a gradual introduction to the mathematical and platforming mechanics before the player progresses to more challenging levels.

## Level Design

The game contains four selectable levels, each designed to provide a different gameplay experience.

| Level | Environment | Time Limit | Difficulty |
|---|---|---|---|
| Tutorial | First Gate | 120 seconds | Beginner |
| Easy | Meadow | 120 seconds | Easy |
| Medium | Storm Bridge | 90 seconds | Intermediate |
| Hard | Citadel | 60 seconds | Advanced |

### Tutorial – First Gate

Introduces the basic controls, number collection system, and gate mechanics through animated guidance and simple challenges.

### Easy – Meadow

Provides accessible platforms and mathematical challenges, allowing players to practice the core mechanics independently.

### Medium – Storm Bridge

Introduces more challenging platform layouts, additional numerical choices, and a moving hazard.

Players must balance mathematical decisions with movement and timing.

### Hard – Citadel

Provides the most challenging environment, featuring narrower platforms, two moving hazards, distractor numbers, and a shorter time limit.

Players must demonstrate mathematical accuracy, movement control, and effective time management.

## Main Menu

The main menu allows players to immediately select any of the four available levels.

Players can explore different difficulty levels without completing earlier levels first. Retry and level selection options allow players to quickly restart or explore another environment.

## Physics and Animation

The game uses Unity's 2D physics system to support interactive gameplay.

Physics and animation features include:

- Player movement and gravity.
- Jumping and platform collisions.
- Number pickup trigger detection.
- Moving hazards.
- Gate interaction.
- Animated guidance indicators.
- Pulsating visual effects.

These components provide responsive movement and clear visual feedback.

## Live Ops

Math Kingdom includes a Live Ops system that demonstrates how gameplay parameters can be modified while the game is running.

The player movement speed can be increased or decreased using the Faster and Slower buttons.

The configuration system also supports reloading gameplay parameters from a JSON configuration file.

Configuration file:

`Assets/StreamingAssets/liveops.json`

This system demonstrates how developers can adjust gameplay settings and introduce dynamic events without redesigning the entire game.

## Software Architecture

The project follows a modular architecture in which individual components are responsible for specific gameplay behaviors.

Game rules, player movement, level generation, user interface, configuration management, and object interactions are separated into dedicated scripts.

This approach improves maintainability, flexibility, readability, and future development.

### Main Components

| Component | Responsibility |
|---|---|
| GameBootstrap | Level generation and game initialization |
| PlatformPlayer | Player movement and jumping |
| Controls | Keyboard and on-screen input |
| NumberRules | Mathematical rules and number validation |
| Session | Game state and session management |
| KingdomHUD | Menus, timer and gameplay interface |
| Pickup2D | Number pickup interactions |
| MovingHazard | Moving obstacle behavior |
| Pulse | Animated visual effects |
| LiveConfig | Runtime configuration management |

### Source Code

- [GameBootstrap](Assets/Scripts/GameBootstrap.cs#L1-L20)
- [PlatformPlayer](Assets/Scripts/PlatformPlayer.cs#L1-L8)
- [Controls](Assets/Scripts/Controls.cs#L1-L8)
- [NumberRules](Assets/Scripts/NumberRules.cs#L1-L10)
- [Session](Assets/Scripts/Session.cs#L1-L15)
- [KingdomHUD](Assets/Scripts/KingdomHUD.cs#L1-L16)
- [Pickup2D](Assets/Scripts/Pickup2D.cs#L1-L3)
- [MovingHazard](Assets/Scripts/MovingHazard.cs#L1-L3)
- [Pulse](Assets/Scripts/Pulse.cs#L1-L3)
- [LiveConfig](Assets/Scripts/LiveConfig.cs#L1-L14)

## Configuration and Flexibility

Level definitions and gameplay parameters can be adjusted through the Unity Inspector.

The configurable architecture allows developers to modify level layouts, difficulty, timers, and gameplay behavior without unnecessarily rewriting the underlying systems.

## Unit Testing

The project includes automated Edit Mode unit tests using the Unity Test Framework.

The tests cover:

- Exact target sum validation.
- Incorrect sum handling.
- Number combination feasibility.
- Game session transitions.

[Test source code](Assets/Tests/Editor/RulesTests.cs)

To execute the tests:

1. Open the project in Unity.
2. Navigate to Window > General > Test Runner.
3. Select EditMode.
4. Click Run All.

## Interactive Story

Math Kingdom also includes a branching interactive story developed using Twine.

The story expands the game's narrative and allows players to explore the kingdom through meaningful decisions and alternative paths.

- [Playable interactive story](math-kingdom-story.html)
- [Editable Twine source](math-kingdom-story.twee)
- [Dramatic elements and game design](dramatic-elements.md)

## Technologies

- Unity 6
- C#
- Unity 2D Physics
- Unity Test Framework
- JSON configuration
- Twine
- HTML
- WebGL
- Git and GitHub

## Project Structure

```text
MathKingdom2D/
├── Assets/
│   ├── Editor/
│   ├── Scenes/
│   ├── Scripts/
│   ├── StreamingAssets/
│   └── Tests/
├── Packages/
├── ProjectSettings/
├── dramatic-elements.md
├── math-kingdom-story.html
├── math-kingdom-story.twee
└── README.md
```

## Running the Project

1. Clone or download the repository.
2. Open Unity Hub.
3. Add the project folder.
4. Open the project using Unity 6.
5. Allow Unity to import the required packages.
6. Open the Main scene.
7. Press Play.

If the Main scene has not been generated, use the Generate Main Scene option available in the project editor menu.

## WebGL Build

The project supports building for web browsers using Unity's Web platform.

Select the Web platform through Build Profiles and generate the browser build.

## Future Development

Potential improvements include:

- Additional mathematical operations.
- More environments and levels.
- Adaptive difficulty.
- Expanded narrative content.
- Additional enemies and hazards.
- Improved visual effects and sound design.
- Player progression and achievement systems.

## Conclusion

Math Kingdom combines educational challenges with interactive platforming to create an experience that rewards both mathematical understanding and gameplay skills.

Its modular architecture, configurable levels, interactive narrative, runtime configuration system, and automated tests provide a foundation for continued development.


Linkt to ITCH -https://yvvvvvv.itch.io/mathkingdom2d
