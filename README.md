# Modrinth Collection Downloader

🚀 **[Open the Web App](https://easy-modrinth-collection-downloader.vercel.app/)**

A lightweight, Modrinth-styled web tool that lets you download entire Modrinth collections for your chosen Minecraft version and mod loader directly as a ZIP file in your browser.

## Features

- **Collection Import:** Supports full Modrinth collection URLs as well as direct collection IDs.
- **Version & Loader Selection:** Filters all projects by Minecraft version (including optional snapshots) and loader (Fabric, NeoForge, Forge, Quilt, Paper, etc.).
- **Compatibility Check:** Shows which mods, resource packs, and shaders are available for your selected combination before downloading.
- **Automatic Folder Structure:** Cleanly organizes downloaded files inside the ZIP into `mods/`, `resourcepacks/`, and `shaderpacks/`.
- **Dependencies:** Optionally includes required dependencies automatically.
- **100% Client-Side:** No backend required — all requests run directly against the public Modrinth API in your browser.

## Usage

1. Open the [Modrinth Collection Downloader](https://easy-modrinth-collection-downloader.vercel.app/) (or clone the repository).
2. Paste the URL or ID of any public Modrinth collection.
3. Choose your Minecraft version and mod loader.
4. Click **Download ZIP**.

## Running Locally

Since the entire app lives in a single HTML file, you can simply open `index.html` directly in your browser (or serve it with a local dev server like VS Code Live Server).

## Disclaimer

This project is not affiliated with or endorsed by Modrinth or Mojang AB. All project metadata and files are fetched directly from the public [Modrinth API](https://docs.modrinth.com/).
