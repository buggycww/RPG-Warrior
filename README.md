
# RPG_Warrior

A third-person action RPG prototype built with **Unreal Engine 5.6 and C++**, using Unreal's Gameplay Ability System (GAS) to handle combat, abilities, attributes, and gameplay effects.

This is a tutorial-based learning project, developed by following a series of Unreal Engine tutorials with some personal modifications. The main goal was to gain practical experience with Unreal C++, GAS, gameplay architecture, and AI systems.

## Tools Used

- Unreal Engine 5.6
- C++
- Gameplay Ability System (GAS)
- Enhanced Input
- Behaviour Trees & Blackboard
- AI Perception
- Environment Query System (EQS)
- Animation Blueprints & Linked Animation Layers
- Motion Warping

## Features

### Gameplay Ability System (GAS)

The Gameplay Ability System handles the core combat mechanics, including abilities, damage calculation, attributes, and gameplay events.

| System | Implementation |
|---|---|
| Gameplay Abilities | Shared ability base classes for hero and enemy abilities, with cached access to their owning characters and components. |
| Gameplay Effects | Instant, duration-based, and infinite effects for damage and status changes. |
| Attribute Sets | Health, rage, attack power, and defense attributes, with automatic attribute accessors. |
| Damage Calculation | Custom execution calculation that determines final damage using captured attributes. |
| Gameplay Tags | Native gameplay tags for input, abilities, player, enemy, and combat states. |
| SetByCaller | Passes dynamic values such as base damage and combo multipliers into gameplay effects. |
| Ability Initialization | Startup abilities and effects are granted through data assets rather than hard-coded logic. |
| Gameplay Cues & Events | Handles hit and death feedback, as well as communication between animations and gameplay abilities. |

### Combat

Implemented the core melee combat systems, connecting weapon collision, animation, and GAS.

- **Weapon hit detection** — Animation notify states toggle weapon collision during specific attack frames.
- **Combo system** — Light and heavy attacks use separate combo counters to scale damage.
- **Hit tracking** — Prevents the same actor from receiving multiple hits during a single swing.
- **Damage calculation** — Damage is processed through GAS execution calculations using attack and defense attributes.
- **Hit reactions and death** — Shared gameplay ability and tag systems handle reactions for both hero and enemy characters.
- **Hit pause** — Brief hit-stop effect for combat impact feedback.
- **Weapon handling** — Equip and unequip abilities manage weapon spawning, registration, and animation layer switching.

### Characters & Animation

Uses a shared character architecture to reduce duplicated logic between hero and enemy characters.

| Component | Implementation |
|---|---|
| Character hierarchy | Shared base character containing the Ability System Component, Attribute Set, and common gameplay components. |
| Animation instances | Inherited animation instance hierarchy for shared locomotion and character-specific animation logic. |
| Linked animation layers | Dynamically switches animation layers based on the equipped weapon, allowing different weapon movesets. |
| Motion Warping | Adjusts character positioning and rotation during attacks to better align with targets. |
| Animation Notifies | Connects animation events to gameplay systems, including weapon collision, gameplay events, and hit-stop effects. |

### Enemy AI

Implemented enemy behaviour using Unreal's AI framework, combining perception, behaviour trees, and environment queries.

- **AI Perception** — Sight-based target detection using `UAIPerceptionComponent`.
- **Team Attitude** — Uses `IGenericTeamAgentInterface` to determine friendly and hostile actors.
- **Behaviour Trees & Blackboards** — Controls enemy decision-making and behaviour.
- **Custom AI Nodes** — C++ behaviour tree tasks and services for target tracking and rotation.
- **Environment Query System (EQS)** — Finds suitable positions for enemy movement and combat.
- **Combat Behaviour** — Handles aggro, strafing, target orientation, and attack selection.

### UI

Implemented a component-based UI system that receives gameplay updates through delegates rather than constantly polling for changes.

- **Hero HUD** — Displays health, rage, and equipped weapon information.
- **Enemy Health Bars** — Displays enemy health above their characters.
- **UI Components** — Separate base, hero, and enemy UI components expose the relevant gameplay data.
- **Event-driven Updates** — Attribute changes broadcast through delegates to update UI elements when values change.

### Weapons

A shared weapon actor architecture that supports different weapon types and their associated combat data.

- Shared weapon base class with hero-specific weapon functionality.
- Tag-based weapon registration using `FGameplayTag` keys.
- Weapon-specific damage values, meshes, collision boxes, and animation layers.
- Supports adding new weapons primarily through data configuration.

---

## Code Architecture

The project uses a combination of inheritance, composition, interfaces, and data-driven configuration to keep gameplay systems modular.

| Design Approach | Purpose |
|---|---|
| Inheritance | Shared character and animation base classes contain common functionality, with hero and enemy subclasses extending them. |
| Composition | Separate components handle combat, input, and UI functionality instead of placing everything inside the character class. |
| Interfaces | Combat and UI interfaces provide access to gameplay components without requiring dependencies on specific character classes. |
| Data-Driven Design | Data assets configure input mappings, startup abilities, gameplay effects, and weapon properties. |
| Gameplay Tags | Tag-based lookups are used for weapons, abilities, input actions, and dynamic gameplay effect values. |
| Delegates | Event-driven communication allows systems such as attributes and UI to respond to changes without direct dependencies. |
