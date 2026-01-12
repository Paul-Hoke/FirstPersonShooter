# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an Unreal Engine 5.7 first-person game project with two distinct gameplay variants:
- **Variant_Shooter**: Combat-focused FPS with AI enemies, weapons, and health systems
- **Variant_Horror**: Exploration-focused horror experience with stamina-based sprinting and flashlight

Both variants share a common base character class hierarchy and use Unreal's Enhanced Input system.

## Build Commands

### Open in Unreal Editor
```
FirstPersonShooter.uproject
```
Double-click the .uproject file or launch from Epic Games Launcher.

### Build from Visual Studio
```
Open FirstPersonShooter.sln
Build > Build Solution (Ctrl+Shift+B)
```

### Generate Project Files (if needed)
Right-click `FirstPersonShooter.uproject` > "Generate Visual Studio project files"

### Build from Command Line
```
"C:\Program Files\Epic Games\UE_5.7\Engine\Build\BatchFiles\Build.bat" FirstPersonShooter Win64 Development "C:\Users\hokep\git\FirstPersonShooter\FirstPersonShooter.uproject" -waitmutex
```

## Architecture

### Class Hierarchy

**Base Classes** (Source/FirstPersonShooter/):
- `AFirstPersonShooterCharacter`: Abstract base for all first-person characters
  - Provides first-person mesh (arms), camera, and Enhanced Input actions (move, look, jump)
  - Implements `Do*` methods (DoMove, DoAim, DoJump) that can be called from input or UI
- `AFirstPersonShooterGameMode`: Abstract base game mode
- `AFirstPersonShooterPlayerController`: Base player controller with UI management

**Shooter Variant** (Source/FirstPersonShooter/Variant_Shooter/):
- `AShooterCharacter`: Player character with weapons, health, and team system
  - Implements `IShooterWeaponHolder` interface for weapon management
  - Manages weapon inventory, switching, firing, and respawning
- `AShooterNPC`: AI-controlled enemy character
  - Also implements `IShooterWeaponHolder` for consistent weapon behavior
  - Controlled by StateTree-based AI through `AShooterAIController`
  - Ragdoll death with deferred destruction
- `AShooterAIController`: Controls NPCs using StateTree AI
  - Uses AI Perception Component (sight/hearing) for target detection
  - Exposes delegates for StateTree task integration

**Horror Variant** (Source/FirstPersonShooter/Variant_Horror/):
- `AHorrorCharacter`: Player character with stamina-based sprinting
  - SpotLight component for flashlight
  - Sprint meter with recovery mechanics

### Weapon System (Variant_Shooter/Weapons/)

The weapon system uses an interface-based design for flexibility:
- `IShooterWeaponHolder`: Interface implemented by both players and NPCs
  - Decouples weapon logic from character implementation
  - Handles mesh attachment, animations, HUD updates, and aim calculations
- `AShooterWeapon`: Base weapon actor with first/third person meshes
  - Spawns projectiles (`AShooterProjectile`)
  - Supports full-auto and semi-auto firing modes
  - **Ammo system**: Tracks magazine ammo (`CurrentBullets`) and total ammo reserves (`CurrentTotalAmmo`)
  - Auto-reloads from total ammo when magazine depletes
  - Manages recoil, aim variance, and AI perception (noise)
- `AShooterPickup`: Weapon pickup actors
- `AShooterNPCSpawner`: Spawns waves of NPCs

**Default Weapon Spawning**: Characters can spawn with a default weapon configured via the `DefaultWeaponClass` property (set in Blueprint). On BeginPlay, if configured, the character automatically spawns and equips the weapon.

### AI System (Variant_Shooter/AI/)

The AI uses Unreal's StateTree system:
- `AShooterAIController`: Main AI controller with StateTree and AI Perception
- `AShooterStateTreeUtility`: Utility functions for StateTree tasks
- `UEnvQueryContext_Target`: Environment Query System context for target acquisition
- StateTree behavior is configured in Blueprints/Data Assets in the Content browser

### UI (UMG Widgets)

- Shooter variant: `UShooterUI` (health, ammo), `UShooterBulletCounterUI`
  - `BP_UpdateBulletCounter(MagazineSize, BulletCount, TotalAmmo)` - Called to update ammo display
  - Displays format: "magazine / total" (e.g., "30 / 180")
- Horror variant: `UHorrorUI` (sprint meter)
- UI updates via delegates from characters (e.g., `OnBulletCountUpdated`, `OnSprintMeterUpdated`)
- Delegates are multicast dynamic, allowing multiple listeners (typically PlayerController subscribes)

## Module Dependencies

Listed in FirstPersonShooter.Build.cs:
- Core, CoreUObject, Engine, InputCore
- EnhancedInput (for input actions)
- AIModule (for AI controllers, perception, behavior trees)
- StateTreeModule, GameplayStateTreeModule (for StateTree AI)
- UMG, Slate (for UI widgets)

## Content Organization

- `Content/FirstPerson/`: Shared first-person assets
- `Content/Variant_Shooter/`: Shooter-specific Blueprints, materials, maps
- `Content/Variant_Horror/`: Horror-specific assets
- `Content/Weapons/`: Weapon meshes, animations, projectile effects
- `Content/Characters/`: Character meshes and animations
- `Content/Input/`: Enhanced Input Mapping Contexts and Actions

## Key Patterns

### Input Handling
Uses Enhanced Input system with a two-layer design:
1. Input Actions bind to private methods (e.g., `MoveInput`, `LookInput`)
2. Private methods call public `Do*` methods (e.g., `DoMove`, `DoAim`)
3. This allows both input and UI/code to trigger actions consistently

### Weapon Holder Interface
Both `AShooterCharacter` and `AShooterNPC` implement `IShooterWeaponHolder`, allowing `AShooterWeapon` to interact with any weapon owner uniformly. The interface handles:
- Mesh attachment (first/third person)
- Animation playback
- Aim target calculation (line traces from camera)
- HUD updates
- Weapon switching

### AI Perception Integration
Weapons emit noise events for AI perception when fired. NPCs detect players through:
- Sight (direct line of sight)
- Hearing (weapon fire, footsteps via PawnNoiseEmitterComponent)
- Team identification via TeamByte property

### Delegates for Decoupling
Characters expose delegates (e.g., `OnBulletCountUpdated`, `OnDamaged`, `OnPawnDeath`) that UI widgets and game systems bind to, avoiding tight coupling.

**Ammo Update Flow**:
1. Weapon fires → `AShooterWeapon::FireProjectile()` decrements `CurrentBullets`
2. If magazine empty, reload from `CurrentTotalAmmo`
3. Weapon calls `WeaponOwner->UpdateWeaponHUD(CurrentAmmo, MagazineSize, TotalAmmo)`
4. Character broadcasts `OnBulletCountUpdated` delegate
5. PlayerController receives event → calls `BulletCounterUI->BP_UpdateBulletCounter()`
6. Blueprint UI widget updates display

## Common Tasks

### Adding a New Weapon
1. Create Blueprint child of `AShooterWeapon` in Content browser
2. Configure properties:
   - `ProjectileClass`: Type of projectile to spawn
   - `MagazineSize`: Bullets per magazine (default: 10)
   - `MaxTotalAmmo`: Total ammo reserves (default: 180)
   - `RefireRate`: Time between shots in seconds
   - `bFullAuto`: Auto vs semi-auto firing
3. Configure meshes and sockets (MuzzleSocketName for projectile spawn point)
4. Set animation blueprints for first/third person
5. Add weapon to character via `DefaultWeaponClass` (Blueprint) or `AddWeaponClass()` (C++/pickups)

### Modifying AI Behavior
1. Locate StateTree asset in `Content/Variant_Shooter/AI/`
2. Edit StateTree tasks, evaluators, and transitions in editor
3. C++ tasks can hook into `AShooterAIController` delegates

### Creating a New Character Variant
1. Inherit from `AFirstPersonShooterCharacter` (or variant-specific base)
2. Override `Do*` methods for custom input handling
3. Call `Super::SetupPlayerInputComponent()` and bind additional actions
4. Create corresponding GameMode and PlayerController classes

### Adjusting Character Properties
Most gameplay properties are exposed as `UPROPERTY(EditAnywhere)`:
- Health: `MaxHP` in `AShooterCharacter`
- Speed: `WalkSpeed`, `SprintSpeed` in character classes
- Weapon stats: `MagazineSize`, `MaxTotalAmmo`, `RefireRate`, `FiringRecoil` in `AShooterWeapon`
- AI perception: Range, sight radius in AIPerception component (Blueprint)
- Default weapon: `DefaultWeaponClass` in `AShooterCharacter` (set in BP_ShooterCharacter Blueprint)

### Making Characters Spawn with Weapons
1. Open the character Blueprint (e.g., `BP_ShooterCharacter`)
2. Set `Default Weapon Class` property to desired weapon Blueprint (e.g., `BP_ShooterWeapon_Rifle`)
3. Character will automatically spawn with this weapon equipped on BeginPlay
4. Note: NPCs use `WeaponClass` property instead and spawn weapons differently

## Important Implementation Details

### Ammo System
- **Magazine ammo** (`CurrentBullets`): Bullets currently in the weapon's magazine
- **Total ammo** (`CurrentTotalAmmo`): Reserve ammunition pool
- When magazine empties, weapon automatically reloads: `CurrentBullets = min(MagazineSize, CurrentTotalAmmo)`
- Total ammo decrements during reload
- When total ammo reaches 0, weapon can no longer reload (magazine stays at 0)
- Both values displayed in UI as "magazine / total" format

### Interface-Based Architecture
The `IShooterWeaponHolder` interface allows any actor to hold and fire weapons:
- `UpdateWeaponHUD(CurrentAmmo, MagazineSize, TotalAmmo)` - Called after each shot
- `GetWeaponTargetLocation()` - Line trace from camera to determine aim point
- `AttachWeaponMeshes(Weapon)` - Attach weapon to character sockets
- Both `AShooterCharacter` and `AShooterNPC` implement this interface
- Weapons call interface methods without knowing the concrete owner type

### Blueprint-C++ Integration
- C++ classes define `BlueprintImplementableEvent` functions (e.g., `BP_UpdateBulletCounter`)
- Blueprint widgets override these events to update visual elements
- Delegates broadcast from C++ → received by PlayerController → forwarded to Blueprint UI
- This separation allows visual design in Blueprint while logic stays in C++

## Plugins Used

- StateTree: Modern hierarchical state machine system (replaces Behavior Trees)
- GameplayStateTree: Gameplay-specific StateTree integration
- ModelingToolsEditorMode: Editor-only 3D modeling tools

## Code Style Guidelines

### C++ Style
- Follow Unreal Engine coding standards
- Use `UPROPERTY()` macros for Blueprint-exposed variables
- Prefix classes: `A` for Actors, `U` for UObjects, `F` for structs, `I` for interfaces
- Use `TObjectPtr<>` for object references in Unreal 5.7+
- Comments: Use `//` for single-line, `/** */` for documentation above declarations

### Blueprint Naming
- Prefix with `BP_` for Blueprint classes (e.g., `BP_ShooterCharacter`)
- Prefix with `UI_` for widget blueprints (e.g., `UI_ShooterBulletCounter`)
- Use descriptive names that match C++ parent class

### File Organization
- Keep C++ headers (.h) and implementations (.cpp) in sync
- Interface declarations in separate files (e.g., `ShooterWeaponHolder.h`)
- Group related classes by feature (Weapons, AI, UI folders)

## Version Control Notes

### Files to Ignore
The following should NOT be committed (already in .gitignore):
- `Binaries/`, `Intermediate/`, `DerivedDataCache/` (build artifacts)
- `Saved/` (editor cache, logs, screenshots)
- `.vs/`, `*.sln`, `*.suo` (IDE-specific files - regenerate as needed)
- `*.uasset` and `*.umap` files require LFS for large game projects (currently not configured)