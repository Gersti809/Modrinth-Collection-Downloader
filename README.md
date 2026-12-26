# Modrinth Collection Downloader

Ein leichtgewichtiges Web-Tool im Modrinth-Stil, mit dem sich komplette Modrinth-Collections für eine gewünschte Minecraft-Version und einen Mod-Loader direkt im Browser als ZIP-Datei herunterladen lassen.

## Features

- **Collection-Import:** Unterstützt komplette Modrinth-Collection-URLs sowie direkte Collection-IDs.
- **Versions- & Loader-Auswahl:** Filtert alle Projekte nach Minecraft-Version (inkl. optionaler Snapshots) und Loader (Fabric, NeoForge, Forge, Quilt, Paper usw.).
- **Kompatibilitätsprüfung:** Zeigt vor dem Download an, welche Mods, Resourcepacks und Shader für die gewählte Kombination verfügbar sind.
- **Automatische Ordnerstruktur:** Sortiert heruntergeladene Dateien in der ZIP-Datei sauber in `mods/`, `resourcepacks/` und `shaderpacks/`.
- **Dependencies:** Lädt auf Wunsch benötigte Abhängigkeiten direkt mit herunter.
- **100 % Client-Side:** Kein Backend nötig – alle Anfragen laufen direkt über die öffentliche Modrinth API im Browser.

## Nutzung

1. Repository klonen oder direkt über GitHub Pages / Vercel öffnen.
2. Link oder ID einer öffentlichen Modrinth-Collection einfügen.
3. Minecraft-Version und Mod-Loader auswählen.
4. Auf **Download ZIP** klicken.

## Lokales Ausführen

Da das Projekt aus einer einzigen HTML-Datei besteht, reicht es aus, `index.html` direkt im Browser zu öffnen (oder über einen lokalen Server wie VS Code Live Server zu starten).

## Hinweis

Dieses Projekt steht in keiner offiziellen Verbindung zu Modrinth oder Mojang AB. Alle Projektdaten und Downloads stammen direkt von der öffentlichen [Modrinth API](https://docs.modrinth.com/).
