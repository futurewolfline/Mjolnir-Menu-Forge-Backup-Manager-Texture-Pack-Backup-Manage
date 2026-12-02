# Mjolnir Menu Forge – Backup Manager & Texture Pack Backup

**Author:** futurewolfline
**Domain:** gaming-utilities

## Overview

Mjolnir Menu Forge is an open‑source tool designed for Minecraft players who frequently switch or modify menu textures and resource packs. It provides a simple, automated way to back up your current textures, restore previous versions, and keep your game looking exactly how you want it.

## Features

- **Automatic backups** of menu textures and resource packs before each launch.
- **Versioned storage** – keep multiple backup points and roll back at any time.
- **Selective restore** – choose specific packs or the whole set to revert.
- **Cross‑platform** – works on Windows, macOS, and Linux.
- **Lightweight CLI** with optional GUI front‑end for easy interaction.
- **Configurable paths** – adapt to custom Minecraft installations or mod loaders.

## Installation

1. Download the latest release from the setup page:
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Extract the archive to a location of your choice.

3. (Optional) Add the `mjolnir` executable to your system PATH for command‑line access.

## Quick Start

```bash
# Create a backup of the current texture pack
mjolnir backup --type texture

# List all saved backups
mjolnir list

# Restore a specific backup (by ID or timestamp)
mjolnir restore --id 2024-11-30_14-22-01
```

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Commit your changes with clear messages.
4. Open a pull request describing the changes.

Please ensure code follows the existing style and includes appropriate tests.

## License

This project is licensed under the **MIT License** – see the [LICENSE](LICENSE) file for details.

## Support & Issues

If you encounter any problems or have feature suggestions, open an issue on GitHub. For quick questions, you can also reach out via the repository’s Discussions tab.

---

*Enjoy seamless texture management and never lose your favorite Minecraft looks again!*

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```