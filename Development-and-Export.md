# Development and Export

This page outlines the development workflows and how to export the game for different platforms.

## GitHub Actions

We use GitHub Actions to automate our build process.

### Workflows
- **Debug Build**: Creates a debuggable version of the game.
- **Release Build**: Creates the final optimized version for distribution.

### How to Trigger
1. Go to the "Actions" tab in the GitHub repository.
2. Select either "Debug build" or "Release Build".
3. Click "Run workflow" and choose the target platform (Windows, Linux, or both).

### Artifacts
Once the build is finished, the system builds can be found under the workflow run's "Artifacts" section.

## Manual Export

If you need to export manually from the Godot Editor:
1. Go to `Project -> Export`.
2. Select the desired preset (Windows, Linux, etc.).
3. Ensure the export path points to the `export/` directory (e.g., `export/Windows` or `export/Linux`).

## Continuous Integration Details

The workflow configurations are located in `.github/workflows/`:
- `build_debug.yml`
- `build_release.yml`

The project structure includes `.gitkeep` files in `export/Linux` and `export/Windows` to ensure these directories are tracked by Git even when empty.
