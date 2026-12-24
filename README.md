# Final Prototype (featuring Character Controller, Hero Mechanic, Encounter AI)

A third-person character controller, combat prototype and AI encounter built in Unity 6.3 LTS (6000.3.10f1). The project began as a grey-boxed test gym focused on game feel, responsive movement and an interactive hero ability (Milestones 1 and 2). Milestone 3 turns part of the space into a tactical encounter: a rogue fire caster sneaks through a dystopian ice facility, ambushing patrolling ice guards that hunt her down if they spot her.

## Showcase

- **Milestone 1 Video:** https://drive.google.com/file/d/1lejf5UWYw5rFNi1aHRzwxmjI6V3nKUcD/view?usp=sharing
- **Milestone 1 Build:** https://github.com/shezajsyed/milestone1/releases/tag/v1.0
- **Milestone 2 Video:** https://drive.google.com/file/d/1ScnQzkU4wYgCIlq3RkmVgAzv-RyOicm3/view?usp=sharing
- **Milestone 3 Video:** https://drive.google.com/file/d/1G9Zp4i8d8FTQzBYZ7VnelRKeySSgPs_8/view?usp=sharing
- **Milestone 3 Build:** Link pending

- **Final Unity Play Build:** https://play.unity.com/en/games/32a1e0ce-85e1-467b-aa97-8450e1847a30/final-portfolio-build

## Controls

| Action | Keyboard & Mouse | Gamepad |
|---|---|---|
| Move | WASD | Left Stick |
| Look | Mouse | Right Stick |
| Sprint | Left Shift | Left Stick Press |
| Jump | Space | Button South |
| Crouch (hold) | C | Button East |
| Cast Fireball | F | Right Trigger |

## Milestone 3: Guard AI Encounter

**Goal:** defeat every ice guard, then collect the crystal. Touching the crystal early shows a warning and does not win. Losing all health (from guards or damage zones) ends the run.

### Core Design Idea

Guards are only vulnerable while they have **not** noticed you. Once a guard is hunting you (Chase or Attack), fireballs fizzle against it. This turns the fireball into an ambush tool rather than a spam attack, and it makes cover and line of sight the player's main tactical resource: break line of sight, wait for the guard to give up, then strike again.

### AI Finite State Machine

Each guard is driven by an enum-based state machine in `GuardAI.cs`, with distinct rules per state.

| State | Behaviour | Speed | Telegraph | Fireball damage? |
|---|---|---|---|---|
| **Patrol** | Cycles through waypoints | Slow | Normal ice colour | Yes |
| **Investigate** | Walks to the player's last known position, looks around, then returns to patrol | Medium | Yellow tint | Yes |
| **Chase** | Pursues the player and stops short of attack range | Fast | Red tint | No (blocked) |
| **Attack** | Stops, faces the player, deals damage on a cooldown | Stopped | Red tint | No (blocked) |
| **Stunned** | Knocked back and frozen, plays a stagger animation | Stopped | Cyan tint | Yes |

Transitions: seeing the player moves a guard to Chase, and to Attack when in range. Losing sight moves it to Investigate, and a timed search returns it to Patrol. A fireball hit stuns it from any vulnerable state.

### Detection System

- **Vision cone:** distance check plus `Vector3.Angle` against a configurable field of view.
- **Line of sight:** a raycast toward the player; walls, columns and barriers block it, and the guard ignores its own colliders.
- **Visual telegraphing:** colour shifts per state, an animation change on stun, and a Scene-view gizmo that draws the cone, attack range and last known position.

### Navigation

- **Custom-baked NavMesh** (NavMesh Surface, Humanoid agent) covering the floors and stairs.
- **Dynamic obstacle avoidance:** two barriers use `NavMeshObstacle` with Carve and toggle on a timer. Guards re-route around them while they are up and use the route again when they disappear.
- Per-state agent settings (speed and stopping distance) so guards walk right up to waypoints but halt short of the player.

### Level Design

- **Columns and wall pieces** for cover and breaking line of sight.
- **Barriers** that open and close routes, changing which path is safe.
- **Damage zones** on shortcuts, so speed has a cost.
- **Crystal objective** gated behind the guards, creating a risk and reward decision.
- Two guards share patrol waypoints with offset start indices so they do not walk as a pack.

### Combat Interaction

- **Guard attack:** 10 damage on a 1.5 second cooldown while in range and alerted.
- **Fireball ambush:** damages and stuns an unaware guard with knockback. Aim assist leads moving targets slightly.
- **Win and lose:** a `GameManager` counts the guards at start and gates the crystal. Health reaching zero from any source triggers the lose screen, and a Restart button reloads the scene.

### Visuals

- Hit and state feedback through tint colours, stagger animation and enemy health sliders.

## Features From Earlier Milestones

### Character Controller & Movement
- **Input:** Unity's New Input System with keyboard, mouse, and gamepad support.
- **Animation:** Custom Animator Controller with 2D blend trees for locomotion, including idle, walk, run, strafe, jump, and crouch states.
- **Camera:** Cinemachine camera setup with state-driven blending between standing and crouching cameras, breathing noise, and landing impulses.
- **Game Feel:** Coyote time, jump buffering, landing audio synced with camera shake, and a crouch collider that resizes with a headroom check.
- **Environment:** Grey-box gym with dedicated movement challenges for jumping, crouching, sprinting, and the hero mechanic.

### Hero Mechanic: Fireball Combat
- **Ability Configuration:** ScriptableObjects used to centralize fireball attributes, including damage, speed, lifetime, cooldown, audio, and impact VFX references.
- **Casting Animation:** Animator-triggered casting animation integrated with projectile spawning.
- **Projectile System:** Rigidbody-based projectile movement and collision detection.
- **Visual Effects:** Fireball particle effects, smoke trails, sparks, and impact explosions.
- **Audio Feedback:** Casting and impact sound effects with randomized pitch and volume for variation.
- **Combat Feedback:** Enemy damage system with health tracking and a health bar.
- **HUD:** Player health bar and fireball cooldown meter communicate player state and ability availability.

### Health & Damage Systems
- **Player Health:** ScriptableObject-based health data with event-driven UI updates. Any damage source that changes health can trigger game over.
- **Damage Zones:** Trigger-based damage system capable of applying damage at timed intervals.
- **Enemy Health:** Damage handling, health tracking, and defeat behaviour for guards.

## Gym Stations

- Stepping stones: jump
- Pipes: crouch
- Stairs: climb
- Floors: sprint
- Columns and Movable Barriers: hide

## Technical Implementation

| System | Implementation |
|---|---|
| Engine | Unity 6.3 LTS (6000.3.10f1) |
| Input | Unity Input System |
| Camera | Cinemachine |
| Environment | ProBuilder |
| Animation | Animator Controller, 2D Blend Trees, stun state driven by an Animator bool |
| Combat Architecture | ScriptableObjects, C# events and scripts |
| Enemy AI | Enum-based finite state machine (`GuardAI`), NavMeshAgent |
| Detection | Vision cone (`Vector3.Angle`) and raycast line of sight |
| Navigation | Baked NavMesh Surface, NavMeshObstacle (Carve) |
| Projectile Physics | Rigidbody & Colliders |
| Visual Effects | Particle Systems, Shader Graph (ice material) |
| Audio | Audio Sources with randomized pitch and volume |
| UI | Unity UI (health, cooldown, enemy health sliders) and OnGUI win/lose screen |

## Key Scripts

| Script | Purpose |
|---|---|
| `GuardAI.cs` | State machine, vision cone, patrol, investigate, chase, attack, stun and recoil |
| `FireballCaster.cs` | Casting input, aim assist and projectile spawning |
| `FireballProjectile.cs` | Hit handling, ambush rule, damage, impact VFX and audio |
| `EnemyHealth.cs` | Guard health and defeat |
| `PlayerHealth.cs` / `HealthSO.cs` | Event-driven player health and death check |
| `GameManager.cs` | Enemy count, crystal gating, warnings, win and lose screen |
| `Crystal.cs` | Objective pickup |
| `DynamicBarrier.cs` | Timed barrier that toggles a carving NavMeshObstacle |

## How to Run

**Build:** Unzip the downloadable build and run the executable.

**Editor:** Open the project in Unity 6.3 LTS (6000.3.10f1), open `Assets/Scenes/SampleScene`, and press Play. If guards do not move, select the NavMesh Surface object and click **Bake**.

## Credits and References

### Character
Erika Archer. Mixamo (Adobe), https://www.mixamo.com. Accessed 9 October 2026.

### Enemy
Simple Low Poly Base Mesh. Sketchfab, https://sketchfab.com/3d-models/simple-low-poly-base-mesh-d2fcd774f5b645b19e6291c21a038046.

### Crystal
Enchanted Crystal. Mixamo (Adobe), https://sketchfab.com/3d-models/enchanted-crystal-6b01945a041d4ed3b80e14274f0e68c9.

### Animations
All animations applied to Erika Archer and Simple Low Poly Mesh are sourced from Mixamo.

**Milestone 1:** Unarmed Idle, Walking, Running, Running Backward, Right Strafe, Right Strafe Walk, Left Strafe, Left Strafe Walk, Jump, Crouch Walk Right, Crouch Walk Left, Crouch Walk Forward, Crouch Walk Back, and Crouch Idle.

**Milestone 2:** Magic Heal.

**Milestone 3 (guards):** Walking and Injured Stumble Idle.

### Audio

"Classic Footstep SFX" by Matthew Anett. Unity Asset Store, version 1.0 (released 3 July 2020).

https://assetstore.unity.com/packages/audio/sound-fx/classic-footstep-sfx-173668

Licensed under the Standard Unity Asset Store EULA. Accessed 10 October 2026. Landing sound uses the clip "Floor_step16.wav" from this pack.

"Powerful Magic Fireball Impact" by mikiko850. Freesound.

https://freesound.org/people/mikiko850/sounds/848736/

"Boom Explosion" by BennettFilmTeacher. Freesound.

https://freesound.org/people/BennettFilmTeacher/sounds/523783/

### Materials & Visual Effects

"[Free Asset] VFX Particles: Fireball Pack" by SOLODREAM CREATION. Unity Asset Store, version 1.0.1 (released 21 November 2023).

https://assetstore.unity.com/packages/vfx/particles/fire-explosions/free-asset-vfx-particles-fireball-pack-263814

Licensed under the Standard Unity Asset Store EULA.

"Stylized Textures - Vol 123 - Ice" by Yoge. Unity Asset Store, version 1.0 (released 7 February 2025).

https://assetstore.unity.com/packages/2d/textures-materials/stylized-textures-vol-123-ice-309500?srsltid=AY6E963TUWBPzRYI4MjBmHe8d9JnJwbm6TI8_hXA08NEG_ex4yfhpdBa

### Software and Packages

Unity 6.3 LTS (6000.3.10f1); Cinemachine; Input System; ProBuilder; Recorder; AI Navigation (NavMesh Surface); Shader Graph; TextMesh Pro.

### Original Work

Animator Controller and blend trees, PlayerMovement script, Cinemachine camera setup, grey-box gym geometry, fireball combat scripts, health systems, ScriptableObject configurations, UI integration, the guard AI state machine, vision and line-of-sight detection, NavMesh setup and dynamic barriers, level layout, and win and lose logic were created by the author.

### License Note

Mixamo characters and animations are used under Adobe's Mixamo terms. Third-party assets are credited to their respective creators and used under their applicable licenses.

## Reflection

See `Reflection.pdf`, `Milestone2_Reflection.pdf`, and `Milestone3_ Encounter AI.pdf` in this repository.
