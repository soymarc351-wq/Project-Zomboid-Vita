
# Project Zomboid Vita

Experimental native port of Project Zomboid for PlayStation Vita.

**Project Zomboid Vita** is an independent project aiming to bring Project Zomboid to PlayStation Vita, based on **Project Zomboid 3DS** (https://github.com/Nookitlicious/Project-Zomboid-3DS), originally developed by Nookitlicious.

Development began by running and adapting the Nintendo 3DS port on PS Vita. This initial stage brought a console-native interface and controls, a 3D character, and equipped item rendering—initially limited to a bat and an axe, though with texture issues.

From that foundation, the project has evolved into a broader adaptation of gameplay systems, rendering, assets, and survival mechanics.

The goal is to build a portable Project Zomboid experience that takes advantage of PlayStation Vita's physical controls, touchscreen, and hardware capabilities.

---

## Current Project Status

The port already features a functional prototype that allows performing various basic actions within the game environment.

### Implemented Features
- Rendering via `libvita2d`.
- Character movement.
- Controls adapted for PlayStation Vita.
- Door interaction.
- Ability to drink water.
- Working stairs.
- Basic loot system.
- External data reading and usage.
- Adaptation of Project Zomboid Build 41 assets.
- Functional game environment execution.

### Ongoing Development
- Implementation of 3D character models.
- Skeleton and bone integration for models.
- User interface improvements.
- Adaptation of windows and menus.
- Rendering improvements.
- Performance optimization.
- Adaptation of additional survival systems.

---

## Reference Project Features

The original Nintendo 3DS project adapts various systems and elements from Project Zomboid. These features serve as a reference to study which systems can be ported or rebuilt in the PS Vita version.

### Graphics & Rendering
- 3D zombies.
- Ground-rendered items.
- Trees and rocks from Build 42 assets.
- Day and night cycle.
- Nighttime lighting.
- Rain and snow.
- Puddles and environmental effects.
- Visible clothing on characters.
- Build 42-based animations.
- PC-like fonts.
- Extended zoom range.

### Interface & Menus
- Main menu.
- PC-style windows.
- Pause menu.
- Map with notes and drawing support.
- Progressive map discovery.
- Support for eight languages.
- Multiple save slots system.

### Character System
- Professions.
- Positive and negative traits.
- Skills.
- Moodles and character states.
- Wounds.
- Infection.
- Burns.
- Perishable food.
- Ability to sit and sleep.

### Combat
- Various melee weapons.
- Firearms.
- M16 burst fire.
- Molotov cocktails and explosives.
- Fire system.
- Sledgehammer usage.

### Zombies
- Horde spawning.
- AI improvements.
- Zombies capable of damaging vehicles.
- Graves and corpses.

### Vehicles
- Different vehicle types.
- Trailers.
- Key system.
- Hotwiring.
- Mechanics and repair.
- Trunks.
- Sirens.
- Individual part damage.
- Limited fuel.
- Pushing vehicles with other vehicles.

### World & Environment
- Loot based on furniture and building type.
- Breakable store windows.
- TVs and radios.
- World events.
- Weather system.
- Power shutoff.
- Water shutoff.

### Survival
- Building.
- Rainwater collection.
- Foraging.
- Fishing.
- Net fishing.
- Farming.
- Fertilizer usage.
- Crop diseases/pests.
- Campfires.
- Tent building.
- Animals.

### Sandbox Mode
- God mode.
- Item spawning.
- Unlimited building tools.

> **Note:** These features correspond to the reference project and the systems being studied or adapted. They do not represent a list of features currently available in the PS Vita port.

---

## Data & Compatibility

The project uses Project Zomboid assets—primarily from **Build 41**—and is currently in the process of adapting game data and structures.

Assets must be prepared using conversion tools so they can be used on PlayStation Vita.

### DATA Download
- [Download Project Zomboid Vita DATA (Google Drive)](https://drive.google.com/file/d/1NgTBKI6FI_pOvkFBlJIh7MHZ4o2Poqqe/view?usp=drivesdk)

### File Location
Data files must be placed in:
`ux0:data/zomboidvita/`

Included resources:
- `world12`
- `assets`
- `actors25.pzh`
- Available map files.
- Other resources required for execution.

---

## Installation

### Requirements
- PlayStation Vita with **HENkaku** or **Ensō**.
- **VitaShell**.
- Free space on your memory card.
- `zomboidvita.vpk` file.
- DATA prepared for the port.

### Step 1. Install the VPK
1. Download `zomboidvita.vpk`.
2. Transfer it to your PS Vita via USB or FTP.
3. Open **VitaShell**.
4. Locate the file.
5. Press **X** to install it.

### Step 2. Copy the Data
1. Download the DATA files.
2. Extract the files if they are compressed.
3. Copy the resources to `ux0:data/zomboidvita/`.
4. Make sure the folder structure is preserved.

### Step 3. Launch
Return to the LiveArea and open **Project Zomboid Vita**.

> **Important:** Installing the VPK does not automatically install all external data files.

---

## Upcoming Goals

The next stages of development focus on:
1. Finishing the integration of 3D character models and their skeletons.
2. Improving the interface to make it more comfortable and functional.
3. Continuing the development of interaction systems.
4. Improving rendering and world representation.
5. Progressively expanding survival mechanics.
6. Investigating the adaptation of additional systems from the original project.

---

## Credits & Acknowledgments
- **Nookitlicious:** Creator of the original *Project Zomboid 3DS* project, used as the basis for this adaptation.
- **The Indie Stone:** Developers of *Project Zomboid* and owners of its original assets.
- **devkitPro / VitaSDK:** Development tools for PlayStation Vita.
- **libvita2d:** Graphics library used for rendering.

*Project Zomboid Vita* is an independent adaptation and is not officially affiliated with The Indie Stone.

---

## Legal Notice

*Project Zomboid* is the property of **The Indie Stone**.

This project is not intended to distribute commercial copies of the game or appropriate its original assets. Each user must provide their own legally obtained game files.

Contributions, bug reports, and suggestions are welcome!
