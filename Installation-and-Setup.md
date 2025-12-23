# Installation and Setup

This page guides you through setting up the development environment for the Godot Project.

## Prerequisites

- **Godot Engine**: We use the standard version of Godot (without .NET/C# support).
- **Git**: For version control.

## Getting Started

1. **Download Godot**:
   Visit the [Godot Website](https://godotengine.org/download/) and download the version appropriate for your operating system. Ensure you choose the version **without .NET**.

2. **Clone the Repository**:
   ```bash
   git clone <repository-url>
   ```

3. **Open the Project**:
   - Launch Godot Engine.
   - Click "Import" and navigate to the cloned repository folder.
   - Select the `project.godot` file and click "Open".

## Project Structure

- `addons/`: Contains plugins like Dialogic.
- `assets/`: All visual and audio assets.
- `scenes/`: Godot scenes organized by type (Player, Enemies, HUD, Levels).
- `scripts/`: GDScript files for game logic.
- `quests/`: Quest resource files.
