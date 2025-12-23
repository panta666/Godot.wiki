### Development and Export

This page explains how to build and export the game.

#### Export Process
The project is configured to export for Windows, Linux, and MacOS.
1. Open the **Export** menu in Godot (`Project -> Export`).
2. Select the desired preset (Windows, Linux, or MacOS).
3. Ensure the `export/` directory structure exists.

#### CI/CD with GitHub Actions
We use GitHub Actions to automate our builds.
- **Workflows**: Located in `.github/workflows/`.
- **build_debug.yml**: Creates a debug build on every push to the main branch.
- **build_release.yml**: Can be triggered manually for production builds.

#### Directory Structure for Export:
- `export/Linux/`
- `export/Windows/`
- `export/MacOS/`
Each contains a `.gitkeep` file to ensure the folder is tracked even when empty.
