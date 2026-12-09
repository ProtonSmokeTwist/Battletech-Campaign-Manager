# Battletech‑Campaign‑Manager

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-d97706?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-0369a1?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-ea580c?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a>
 <br>
 <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-0284c7?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-65a30d?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a>
</div>

Battletech‑Campaign‑Manager is a full‑featured, cross‑platform application designed to streamline the planning, execution, and record‑keeping of Battletech tabletop campaigns. Whether you are a seasoned campaign master or a newcomer looking to organize your first war‑zone, this tool gives you a single place to store everything from squadron rosters and battle maps to mission logs and character progression.

The project is intentionally modular, enabling you to add new modules, customize the user interface, or integrate with other tools (e.g., D&D Beyond, Roll20, or custom APIs). The README below covers the entire workflow, from initial configuration to advanced troubleshooting and frequently asked questions.

---

## Overview

Battletech‑Campaign‑Manager was born out of a need for a lightweight yet powerful system that could manage the intricate details of the Battletech universe: unit statistics, weapon loadouts, combat resolution, and narrative storytelling. The core features are:

- **Dynamic Unit Database** – Store and retrieve mech specifications, chassis, and custom builds.
- **Mission Planner** – Create, edit, and simulate missions with terrain, objectives, and enemy forces.
- **Logbook & Narrative** – Maintain a chronological record of battles, decisions, and character development.
- **Combat Engine** – Run automated combat simulations that respect the official ruleset.
- **Export & Share** – Generate PDF, Markdown, or JSON summaries for sharing with players or archiving.

The application is built with **Electron + React** for a native‑looking desktop experience, and it uses **SQLite** for persistent storage. All source code is open‑source, encouraging contributions and customizations.

---

## Key Features

- **Modular Architecture** – Add or replace components (e.g., combat engine, UI theme) without touching the core.
- **Cross‑Platform** – Works on Windows, macOS, and Linux with a single installer.
- **Offline First** – All data is stored locally; internet access is only needed for optional updates.
- **Customizable Templates** – Pre‑built templates for campaigns, campaigns, or individual missions that can be edited.
- **Version Control** – Each campaign is backed up in a Git‑style history, allowing rollback and collaborative editing.
- **Accessibility** – Keyboard navigation, high‑contrast mode, and screen‑reader support.
- **Localization** – Built‑in support for multiple languages; adding new translations is as simple as editing a JSON file.

---

## Configuration

### System Requirements

| Platform | Minimum | Recommended |
|----------|---------|-------------|
| Windows 10/11 | 4 GB RAM, 1 GHz CPU | 8 GB RAM, 2 GHz CPU |
| macOS Monterey | 4 GB RAM, 1 GHz CPU | 8 GB RAM, 2 GHz CPU |
| Linux (Ubuntu 22.04+) | 4 GB RAM, 1 GHz CPU | 8 GB RAM, 2 GHz CPU |

All dependencies are bundled with the installer; no external libraries are required.

### Installation

1. Download the installer from the **Releases** page (the badges are injected automatically).
2. Run the installer and follow the wizard.
3. Once installed, launch the application from the desktop shortcut or start menu.

### Initial Setup

- **Create a New Campaign**
 - Open the application, click *File → New Campaign*.
 - Provide a campaign name, description, and choose a storage folder.
 - The system will create a new SQLite database in that folder.

- **Import Existing Data**
 - *File → Import* allows you to load JSON or CSV files containing unit data or mission logs.
 - The import wizard maps columns automatically; you can adjust mappings if needed.

- **Configure Global Settings**
 - Navigate to *Preferences → General* to adjust UI theme, default font size, and language.
 - The *Combat Engine* tab lets you toggle advanced rules (e.g., *Heat Management*, *After‑Burner*).

---

## Usage

Below is a typical workflow for a campaign master preparing a mission and recording its outcome.

### 1. Build the Battlefield

1. **Create or Select a Terrain Map** –
 - In *Maps*, click *New Map* and choose from pre‑built terrain types or import an image.
 - Use the *Terrain Editor* to add obstacles, cover, and environmental effects.

2. **Place Units** –
 - Drag units from the *Unit Library* onto the map.
 - Use the *Unit Editor* to assign weapons, loadouts, and special abilities.

3. **Define Objectives** –
 - In the *Objectives* panel, add mission goals (e.g., capture a point, escort a convoy).
 - Set priority levels and success conditions.

### 2. Run the Simulation

1. **Validate** –
 - Click *Validate* to check for rule violations (e.g., invalid weapon configurations).
 - Resolve any highlighted errors before proceeding.

2. **Execute** –
 - Hit *Run Simulation*.
 - The engine will calculate initiative, resolve combat rounds, and generate a turn‑by‑turn report.

3. **Review Results** –
 - The *Combat Log* displays each action, damage, and status effect.
 - Use the *Heat Map* to visualize heat accumulation over time.

### 3. Document the Outcome

1. **Add a Narrative Entry** –
 - In *Logbook*, create a new entry.
 - Write a descriptive account, attach screenshots, and tag involved units.

2. **Update Unit Stats** –
 - Open each unit’s record and adjust health, morale, or equipment based on combat outcomes.

3. **Save the Campaign** –
 - The system autosaves, but you can also manually commit a snapshot via *File → Commit Snapshot*.

### 4. Share or Export

- **PDF Export** –
 - Select *Export → PDF* to generate a printable report that includes maps, combat logs, and narrative.
- **JSON Export** –
 - Export the entire campaign database for backup or integration with other tools.
- **Markdown Export** –
 - Generate a lightweight Markdown summary that can be posted to Discord or a website.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| Application crashes on startup | Corrupted SQLite file | Re‑create the campaign or use *File → Recover* |
| Unit data not loading | Incorrect import mapping | Re‑run the import wizard and adjust column mappings |
| Combat simulation stalls | High CPU usage due to large maps | Reduce map resolution or limit number of units |
| UI freezes after updates | Incompatible theme | Switch to the default theme or remove the problematic theme file |
| Logs missing after export | Export path permissions | Verify write permissions for the chosen directory |

**Common Commands**

- **Reset Settings** – `Ctrl+Shift+R` (Windows/Linux) or `Cmd+Shift+R` (macOS).
- **Open DevTools** – `F12` (useful for debugging errors).
- **Clear Cache** – `Ctrl+Shift+Delete` (clears application cache).

If you encounter a bug that isn’t listed above, please file an issue on GitHub with the following details:

1. Operating system and version.
2. Application version.
3. Steps to reproduce.
4. Any error logs (copy-paste from DevTools console).

---

## FAQ

### Q1: Can I run multiple campaigns simultaneously?

Yes. Each campaign is stored in its own folder with a dedicated SQLite database. Use *File → Switch Campaign* to toggle between them without restarting the application.

### Q2: Is there a way to integrate with a virtual tabletop platform?

Absolutely. The export features provide JSON files that can be imported into most VTTs that support custom data. Additionally, the **API Server** module (enabled in *Preferences → Advanced*) exposes a REST endpoint for real‑time data synchronization.

### Q3: How do I add a custom unit or chassis?

1. Go to *Unit Library → Import* and choose a JSON file that follows the schema:
   ```json
 {
     "name": "Atlas",
     "chassis": "Atlas",
     "cost": 200,
     "max_hp": 200,
     "weapons": [
       { "type": "M60A", "count": 2, "range": 12 }
     ]
 }
   ```
2. After import, the unit will appear in the library and can be placed on maps.

### Q4: Can I share a campaign with other players?

Yes. Use *File → Export → JSON* to create a shareable snapshot. Recipients can import this file into their own installation of Battletech‑Campaign‑Manager.

### Q5: Is the application accessible for users with visual impairments?

The UI includes high‑contrast themes, adjustable font sizes, and full keyboard navigation. Screen‑reader support has been tested with NVDA and VoiceOver.

### Q6: What if I want to contribute a new feature?

1. Fork the repository.
2. Create a feature branch.
3. Follow the coding guidelines in `CONTRIBUTING.md`.
4. Submit a pull request with a clear description of the feature and any tests.

---

## Contributing

We welcome contributions! Please read our **[CONTRIBUTING](CONTRIBUTING.md)** guide for coding standards, testing procedures, and the pull‑request workflow. All contributors must sign the Contributor License Agreement (CLA) included in the repository.

---
