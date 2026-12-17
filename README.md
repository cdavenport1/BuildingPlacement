# Building Placement Mod

A BepInEx plugin for **Nuclear Option** that adds a comprehensive building, vehicle, and ship placement system with proximity-based construction requirements.

## Overview

This plugin provides an in-game UI for placing structures, vehicles, and ships directly. Each unit type has unique placement requirements based on nearby facility proximity.

## Major Features

### 🏗️ Three-Category Placement System

The mod organizes all placeable units into three categories:

#### **1. Structures (Buildings)**
- Requires proximity to a **Jackknife** construction vehicle
- Distance scaling: 50-120m depending on building size and type
- Buildings are snapped to terrain for proper foundation placement
- Includes HQs, power plants, factories, research labs, defensive structures, and more

#### **2. Naval (Ships)**
- Requires proximity to a **Large Factory** facility
- **Distance constraint: 350-800m from Large Factory** (size-dependent)
- Minimum distance requirement: **350m** (must not be placed too close)
- Placement on water surface with proper sea-level intersection
- Dynamic help text shows distance range based on selected ship size
- Timeout: 5 seconds to find a Large Factory or placement is cancelled with refund

#### **3. Vehicles (Ground Units)**
- Requires proximity to a **Vehicle Depot** facility
- Distance requirement: 75m radius
- Includes tanks, APCs, and other ground vehicles
- Timeout: 5 seconds to find a depot or placement is cancelled with refund

### 💰 Faction Funds Display
- Real-time faction funds shown at the top of the UI
- Visual feedback when unit costs are deducted
- Auto-refund if placement timeout occurs

### 🎨 Enhanced User Interface
- Collapsible category headers with expand/collapse toggles
- Dynamic help text showing unit-specific placement requirements
- Clear status messages for placement success/failure
- Build time multiplier controls for customizing construction speed
- Settings button for build time adjustments
- Large window (470px wide, 800px tall) with scrollable unit list

### ⏱️ Build Queueing System
- Queue multiple placements in sequence
- Configurable build time multipliers
- Visual countdown and progress tracking
- Real-time status updates on placement progress

## Installation

1. Ensure you have **BepInEx 5.x** installed for Nuclear Option
2. Download `NuclearOptionBuilder.zip` from the [latest release](https://github.com/cdavenport1/BuildingPlacement/releases/latest) and extract `NuclearOptionBuilder.dll` to:
   ```
   Nuclear Option\BepInEx\plugins\NuclearOptionBuilder\
   ```
3. Copy `NuclearOptionBuilder.pdb` to the same folder (optional, for debugging)
4. Launch Nuclear Option — the mod should load automatically

## Usage

### Placing Units

1. **Select a Unit**: Click on any building, vehicle, or ship in the scrollable list
2. **View Requirements**: The help text updates to show placement rules for your selected unit
3. **Click "SELECT LOCATION"**: Button changes state to "CANCEL LOCATION SELECTION"
4. **Place on Map**: Click on the tactical map or 3D world to attempt placement
5. **Wait for Facility**: The system searches for the required nearby facility (Jackknife, Large Factory, or Vehicle Depot)
6. **Confirm Orientation**: Use prompts to orient the unit if needed
7. **Watch Build Progress**: Status messages show remaining build time

### Build Time Controls

- Click the **DBG (Build Time Controls)** button to open build time adjustment panel
- Use **-** and **+** buttons to adjust the multiplier for new queued placements
- Current multiplier shows in the main UI

### Cancelling Placement

- Click "CANCEL LOCATION SELECTION" to abort an active placement attempt
- No refund is given for completed placements, but cancelled attempts return all funds

## Technical Details

### Facility Detection

- **Jackknife**: Detected by matching unit type names against normalized patterns (case-insensitive)
- **Large Factory**: Detected by Encyclopedia ship unit definitions and building asset names
- **Vehicle Depot**: Detected using VehicleDepot component inspection

### Placement Mechanics

- **Structures**: Raycast from camera through world position, snap to terrain
- **Ships**: Ray-plane intersection at sea level (Datum.LocalSeaY) for camera-independent placement
- **Vehicles**: Standard terrain raycast with snapping

### Distance Validation

Ships enforce proximity constraints:
- **Minimum distance**: 350m from Large Factory (prevents placement too close) and potentially on shallow water where larger ships will get stuck
- **Maximum distance**: 350-800m (size-dependent scaling)

Smaller ships default to 350m max, larger ships scale up to 800m based on their dimensions.

### Build System

- All placements queue and build in sequence
- Configurable build delay (default varies by unit type)
- Timeout for facility searches: 5 seconds (ships and vehicles)
- Auto-refund on timeout failure
- Preview object shows placement location during build countdown

## Configuration

Build time multipliers can be adjusted in-game via the Settings panel. No external config files required for basic usage.

## Requirements

- **Nuclear Option** game
- **BepInEx 5.x** framework
- **.NET Framework 4.7.2** (game requirement)

## Troubleshooting

### "No Large Factory found"
- Ensure a Large Factory is within the required 350-800m range
- Check that the facility is built and active

### Ship placement fails with distance error
- "Ship placed too close" = within 350m of factory (move farther away)
- Beyond max range = outside 800m distance (move closer to factory)

### Building won't place near Jackknife
- Ensure Jackknife is within range (50-120m depending on building type)
- Try placing in a more open area
- Verify unit is selected and not already cancelled

## Development

This is a .NET Framework 4.7.2 project targeting the Nuclear Option BepInEx environment.

### Building from Source

The build references the game's assemblies, so it needs the Nuclear Option install directory. Provide it with any of:

- `-p:GameDir="..."` on the command line
- the `NUCLEAR_OPTION_DIR` environment variable
- a local, git-ignored `BuildingPlacement.csproj.user` file:
  ```xml
  <Project>
    <PropertyGroup>
      <GameDir>C:\Program Files (x86)\Steam\steamapps\common\Nuclear Option</GameDir>
    </PropertyGroup>
  </Project>
  ```

```powershell
dotnet build -p:GameDir="C:\Program Files (x86)\Steam\steamapps\common\Nuclear Option" -c Release
```

Output: `bin\Release\net472\NuclearOptionBuilder.dll`

Rebuild after game updates: the mod is compiled against the game's Unity and `Assembly-CSharp` assemblies, and a stale build can fail at runtime with `MissingMethodException`.

### Project Structure

- `BuilderBuildingPlacementService.cs` - Core placement logic and facility detection
- `BuilderBuildingPlacementUi.cs` - Main UI window rendering
- `BuildingPlacementController.cs` - Update loop and event handling
- `BuilderBuildingPlacementMapService.cs` - Tactical map integration
- Support files for camera, input, UI theming, and settings

## Credits

Thanks to **rose.clara** for the **NOCommander** mod, which this Building Placement plugin is heavily based upon. The NOCommander mod provided the foundation for unit placement mechanics, UI systems, and integration with the Nuclear Option game engine.

## License

See LICENSE file in project root.
