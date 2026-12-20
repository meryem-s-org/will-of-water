<div align="center">

# 💧 Will of Water

### *A single drop crossing the deep desert.*

A 2D endless-runner where you don't control a character. You control a **living stream of water**, and every droplet counts.

![Unity](https://img.shields.io/badge/Unity-2019.4.4f1-black?logo=unity&logoColor=white)
![Language](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)
![Render Pipeline](https://img.shields.io/badge/Render%20Pipeline-URP%207.3.1-blue)
![Audio](https://img.shields.io/badge/Audio-Wwise%202019.2-orange)
![Platforms](https://img.shields.io/badge/Platforms-Windows%20%7C%20macOS-lightgrey)
<img width="959" height="539" alt="Screenshot 2026-12-20 111656" src="https://github.com/user-attachments/assets/168ddc38-f5ae-4d23-b62b-404a2822d06d" />
<img width="959" height="539" alt="Screenshot 2026-12-20 111731" src="https://github.com/user-attachments/assets/eacb7af8-dea9-4a9a-a0a7-21bada9cd178" />
<img width="959" height="539" alt="Screenshot 2026-12-20 111745" src="https://github.com/user-attachments/assets/fe9fa10d-08c8-457a-a404-b3be0e6619eb" />




[Overview](#overview) · [Gameplay](#gameplay) · [Controls](#controls) · [Getting Started](#getting-started) · [Architecture](#architecture) · [Credits](#credits-and-acknowledgements)

</div>

---

## Overview

**Will of Water** is a side-scrolling survival runner built in Unity. The player guides a stream of fluid droplets, rendered as a single cohesive body of water using a real-time **2D metaball shader**, across an endless, procedurally assembled landscape.

The stream is both your avatar and your health bar. Hazards evaporate it, swallow it, or slow it down. To survive, you spend a limited resource called **Will** to leap, vaporise, slow time, or erode obstacles out of your way. The run ends the moment the last droplet is lost.
<img width="959" height="539" alt="Screenshot 2026-12-20 111815" src="https://github.com/user-attachments/assets/5c8a7e22-7893-4f8b-b555-b8dfd88ffeb9" />


### Highlights

- **Fluid-body gameplay.** Health is the number of droplets remaining, not an abstract hit-point value.
- **Metaball rendering.** Droplets merge and split organically, powered by a custom URP renderer feature.
- **Procedural world.** Biome chunks are streamed in and out, joined by dedicated connector tiles for seamless transitions.
- **Resource-driven abilities.** Five abilities draw from a shared, slowly regenerating *Will* pool, forcing meaningful trade-offs.
- **Five hazard types** with distinct counterplay, plus projectile and environmental obstacles.
- **Four game modes** that scale the pace of the crossing.
- **Dynamic day/night cycle** that feeds into the audio mix.
- **Adaptive audio** through Audiokinetic Wwise, with game state exposed as real-time parameters.
- **Code-built Dune-inspired menu.** The title screen, animated dunes, sun, and sand are generated procedurally at runtime.

---

## Gameplay

### The stream

The water moves automatically through the world and is always in one of five states:

| State | Description |
|---|---|
| **Flowing** | Default movement along the ground. |
| **Jumping** | Airborne, clearing ridges and ground hazards. |
| **Misting** | Converted to vapour. Passes through hazards unharmed. |
| **Slowed** | Reduced speed for precise positioning. |
| **Eroding** | Wearing down a clay wall in front of the stream. |

### Water and Will

| Resource | Role |
|---|---|
| **Water** | Your health. Shown as a percentage of the largest droplet count seen during the run. Reach zero and the run is over. |
| **Will** | Your ability budget (max 100, regenerates at 1 per second). |

### Abilities

| Ability | Cost | Effect |
|---|---|---|
| **Jump** | 10 Will | A short leap over ridges and low hazards. |
| **Mist** | 30 Will | Become vapour for 2.5 s. Immune to hazards that harm liquid water. |
| **Slow** | 5 Will / s | Reduces stream speed while held. |
| **Erode** | 8 Will / s | Wears away a clay wall in range (3 s of erosion to break). |
| **Fly** | 15 Will / s | Move up and down while held. |
<img width="959" height="539" alt="Screenshot 2026-12-20 112621" src="https://github.com/user-attachments/assets/fca956eb-ffa6-4b68-9e69-f2a406742dc8" />
<img width="959" height="539" alt="Screenshot 2026-12-20 112543" src="https://github.com/user-attachments/assets/9dfd417a-8326-4cda-adbd-63ca9e6fd2c3" />


### Hazards and obstacles

| Hazard | Behaviour | Counterplay |
|---|---|---|
| **Hot Rock** | Flash-boils touching droplets into steam. | Jump over it or Mist through it. |
| **Thorn Crack** | Swallows every droplet that falls in. | Jump over it or Mist across it. |
| **Sand Slide** | Drags the stream back. No water is lost, but the camera keeps moving. | Cross it quickly before you are pushed off screen. |
| **Sun Zone** | Slowly evaporates droplets while the stream is inside. | Mist is immune. Minimise time in the zone. |
| **Clay Wall** | Blocks the stream entirely. | Hold **Erode** to break it. |
| **Projectiles, rocks, bushes** | Random environmental obstacles from the obstacle generator. | Dodge, jump, or avoid. |

### Biomes

The world is assembled from chunks across five biomes: **Desert, Forest, Grasslands, Taiga, and Tundra**. Authored connector chunks (for example, `DesertForest`, `TundraTaiga`) transition smoothly between any two biomes.

### Game modes

| Mode | Speed | Description |
|---|---|---|
| **Leap** | 1.00× | Normal pace. The default experience. |
| **Compress** | 1.25× | A tighter, faster stream with little room for error. |
| **Drift** | 0.65× | A slow crossing with time to read the dunes. |
| **Thrill** | 1.60× | Full speed. The sun shows no mercy. |

Scores increase with survival time, and your **high score** is saved locally between sessions.
<img width="959" height="539" alt="Screenshot 2026-12-20 111715" src="https://github.com/user-attachments/assets/f425c88f-cd0c-4c7d-ac04-f29962dc42b8" />

---

## Controls

| Action | Input |
|---|---|
| Jump | `Space` |
| Slow the stream | `Left Shift` (hold) |
| Fly up / down | `W` / `S` or `↑` / `↓` (hold) |
| Turn into mist | `M` |
| Erode a clay wall | `E` (hold) |
| Return to menu | `Esc` |
<img width="959" height="539" alt="Screenshot 2026-12-20 111745" src="https://github.com/user-attachments/assets/fe9fa10d-08c8-457a-a404-b3be0e6619eb" />

Input is handled with Unity's **Input System** package.

---
<img width="959" height="539" alt="Screenshot 2026-12-20 112554" src="https://github.com/user-attachments/assets/71fef8da-3a6d-432a-bfb4-0fac464b911b" />

## Getting Started

### Prerequisites

| Requirement | Version |
|---|---|
| [Unity Hub](https://unity.com/download) | Latest |
| Unity Editor | **2019.4.4f1** (see `ProjectSettings/ProjectVersion.txt`) |
| [Audiokinetic Wwise](https://www.audiokinetic.com/download/) *(optional)* | 2019.2.x, only needed to author or regenerate sound banks |

> **Tip:** Using the exact Editor version avoids unnecessary asset re-serialisation and package upgrade prompts.

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/meryem-cmd/will-of-water.git
cd will-of-water

# 2. Open the folder in Unity Hub (Add > Select the project folder)
#    and launch it with Unity 2019.4.4f1.
```

On first launch, Unity will restore the packages listed in `Packages/manifest.json` and rebuild the `Library/` cache. This may take several minutes.

### Running the game

1. Open the scene `Assets/Scenes/DuneMenu.unity`.
2. Press **Play**. Choose a mode and start your crossing.

To run the gameplay scene directly, open `Assets/Scenes/Main.unity`.

### Building

1. Go to **File > Build Settings**.
2. Confirm the scenes are listed with `DuneMenu` first, followed by `Main`.
3. Select your target platform (Windows or macOS) and click **Build**.

---

## Architecture

### Project structure

```
Assets/
├── Scenes/            # DuneMenu (title screen), Main (gameplay), Menu (legacy menu)
├── Scripts/           # Core gameplay systems
│   └── Menu/          # Code-built Dune menu, world dressing and in-game HUD
├── Metaballs/         # Metaball rendering system (URP renderer feature + shaders)
├── Prefabs/           # Hazards, obstacles, biome chunks, spawners
├── Sprites/           # Biome chunks, connectors, obstacles, UI art
├── Editor/            # Editor tooling (prefab creation menus)
├── Wwise/             # Wwise Unity integration
├── StreamingAssets/   # Generated Wwise sound banks (Windows and macOS)
├── Resources/         # Menu soundtrack
└── Controls.inputactions
```

### Core systems

| System | Key scripts | Responsibility |
|---|---|---|
| **Stream and abilities** | `MetaballManager`, `WaterHealth` | Droplet lifecycle, stream state, Will economy, jump / mist / slow / erode / fly, win-lose detection. |
| **Hazards** | `HazardBase`, `IHazard`, `HotRock`, `ThornCrack`, `SandSlide`, `SunZone` | A shared base class reports hits through the `MetaballManager.OnHazardHit` event, so HUD, audio and analytics can subscribe without coupling. |
| **Breakables** | `ClayWall`, `IBreakable` | Erodible walls found by the stream through a static registry. |
| **World generation** | `EnvironmentGenerator`, `ChunksData`, `ChunkSpawner`, `ObstacleGenerator` | Streams biome chunk groups and connectors, then populates them with obstacles. |
| **Game flow** | `GameManager`, `UIManager`, `TimeCycle` | Scoring, high-score persistence, game-over handling, day/night cycle. |
| **Menu and presentation** | `DuneMenu`, `DuneWorld`, `DuneInGame`, `GameMode` | Procedural menu UI, atmospheric effects, persistent mode selection. |
| **Audio** | `WaterSpeedRTPC`, `AmountOfWaterRPTC`, Wwise integration | Pushes game state (speed, water level, time of day) into Wwise RTPCs. |

### Design notes

- **Event-driven hazards.** Hazards never touch the HUD or audio directly. They report through a static event, which keeps systems decoupled and easy to extend.
- **Data-driven chunks.** Biome layouts and connector rules live in a `ChunksData` ScriptableObject, so new biomes can be added without code changes.
- **Procedural presentation.** The menu builds its UI, textures, and effects from code, so it needs only a single GameObject in an otherwise empty scene.
- **Editor tooling.** The `Will of Water` menu in the Unity Editor includes shortcuts for generating hazard and wall prefabs.

### Extending the game

**Adding a new hazard**

1. Create a class that derives from `HazardBase`.
2. Override `OnStreamContact` (and optionally `OnStreamStay`).
3. Report its effect with `MetaballManager.ReportHazardHit(name, dropletsLost)`.
4. Turn it into a prefab and add it to the obstacle generator.

```csharp
public class ExampleHazard : HazardBase
{
    public override void OnStreamContact(Metaball2D droplet)
    {
        if (MetaballManager.LoseDroplet(droplet))
            MetaballManager.ReportHazardHit("ExampleHazard", 1);
    }
}
```

---

## Technology stack

| Area | Technology |
|---|---|
| Engine | Unity 2019.4.4f1 (LTS) |
| Language | C# |
| Rendering | Universal Render Pipeline 7.3.1, custom metaball shader |
| Input | Unity Input System 1.0.0 |
| UI | uGUI, TextMesh Pro 2.0.1 |
| Audio | Audiokinetic Wwise (Unity integration 2019.2.x) |

---

## Roadmap

- [ ] Gamepad support
- [ ] Settings for resolution and graphics quality
- [ ] Additional hazards and biome-specific mechanics
- [ ] Online or shared leaderboards
- [ ] Web and Linux builds

---

## Contributing

Contributions, issues and feature requests are welcome.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature`.
3. Commit your changes: `git commit -m "Add your feature"`.
4. Push the branch: `git push origin feature/your-feature`.
5. Open a Pull Request.

Please keep scene and prefab changes focused, since Unity YAML files merge poorly.

---

## Credits and acknowledgements

- **Developers:** [@meryem-cmd](https://github.com/meryem-cmd)  , [@Minahil-Shahid23](https://github.com/Minahil-Shahid23) , [@FATIIMAMIRZAF23](https://github.com/FATIIMAMIRZAF23)
- **Metaball rendering:** based on [metaballs-urp](https://github.com/daniel-ilett/metaballs-urp) by Daniel Ilett, MIT License (see `Assets/Metaballs/COPYING`).
- **Audio middleware:** [Audiokinetic Wwise](https://www.audiokinetic.com/), subject to its own license terms.
- **Text rendering:** Unity TextMesh Pro. Font: Liberation Sans (SIL OFL). Emoji sprites: EmojiOne (see `Assets/TextMesh Pro/Sprites/EmojiOne Attribution.txt`).



<div align="center">

*Water finds a way. Will you?* 💧

</div>
