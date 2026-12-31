# AlgorithcomTechnicalTest

A Unity URP 3D character interaction technical test featuring rigged avatar movement, object grabbing/picking, and seated avatar interactions using Unity Animation Rigging and Cinemachine.

## Key Systems & Features

- **Avatar System (`Assets/Scripts/AvatarSystem/`)**:
  - `AvatarController`: Coordinates avatar state and interactions.
  - `AvatarMovement`: Handles character locomotion and movement control.
  - `AvatarGrab`: Manages grabbing and holding interactive objects using rigged animations.
- **Pickable System (`Assets/Scripts/PickableSystem/`)**:
  - `IPickable`, `Picker`, and `PickableEvent`: Decoupled interface and event pipeline for picking up and interacting with scene objects.
- **Seat System (`Assets/Scripts/SeatSystem/`)**:
  - `ISeatable`, `ISeatableEvent`, and `SeatController`: Handles sitting animations and transitions into/out of seated avatar states.
- **Gameplay Utilities (`Assets/Scripts/GameplaySystem/`)**:
  - `RestartOnKey`: Quick scene restart shortcut for testing.

## Project Structure

```text
AlgorithcomTechnicalTest/
├── Assets/
│   ├── 3rdParty/
│   │   └── VOiD1 Gaming - Free Hologram Shader for Unity URP/
│   ├── Samples/
│   │   └── Animation Rigging/1.1.1/
│   ├── Scenes/
│   │   └── Gameplay.unity
│   └── Scripts/
│       ├── AvatarSystem/
│       ├── GameplaySystem/
│       ├── PickableSystem/
│       └── SeatSystem/
├── Packages/
└── ProjectSettings/
```

## Tech Stack & Requirements

- **Unity Editor**: `2021.3.8f1`
- **Language**: C#
- **Render Pipeline**: Universal Render Pipeline (`com.unity.render-pipelines.universal` `12.1.7`)
- **Key Unity Packages**:
  - Animation Rigging (`com.unity.animation.rigging` `1.1.1`)
  - Cinemachine (`com.unity.cinemachine` `2.8.9`)
  - TextMesh Pro (`3.0.6`), uGUI (`1.0.0`), Timeline (`1.6.4`)

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/ricardj/AlgorithcomTechnicalTest.git
   ```
2. Open the project in **Unity Hub** using Unity `2021.3.8f1`.
3. Open `Assets/Scenes/Gameplay.unity` and press **Play** to test avatar movement, object grabbing, and seating interactions.
