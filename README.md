<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://global.media.stux.dev/logo-light.png"><source media="(prefers-color-scheme: light)" srcset="https://global.media.stux.dev/logo-dark.png"><img src="https://global.media.stux.dev/logo-dark.png" height="100" alt="Stux.Dev Logo"></picture>
</p>

# Stux.Dev Servicepage

A clean and simple placeholder page for a Stux.Dev service that hasn't been set up yet.

## Overview

This repository contains a lightweight HTML page shown in place of a Stux.Dev service that hasn't been configured yet. It points visitors back to Stux.Dev and gives them a way to get in touch.

## Features

- 📄 Simple, clean HTML structure
- ⚡ Lightweight and fast-loading
- 🎨 Ready to customize
- 📱 Responsive design
- ⚖️ Boring Legal Stuff pages (`legal.html` and `legal/`) and a changelog page (`changelog.html`)
- 🚀 Deployed at [servicepage.stux.dev](https://servicepage.stux.dev)

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/StuxDev/servicepage.git
   ```

2. Run `./dev-server.sh [port] [--lan]` (or `dev-server.bat [port] [--lan]` on Windows) and open `http://127.0.0.1:8000`, or deploy to your hosting provider. Add `--lan` to open it from a phone or another device on your local network: it listens on all interfaces instead of `127.0.0.1` only, and prints the addresses to open (usually the `192.168.x.x` one; allow PHP or Python through the firewall if asked).

## Customization

Edit the HTML files to:
- Update the message
- Add your branding and logo
- Customize colors and styling
- Include additional links

## Deployment

This project uses GitHub Pages and can be automatically deployed to your desired domain.

The live version is deployed at [servicepage.stux.dev](https://servicepage.stux.dev).

## Link previews and icons

Every page except the 404 page carries a Discord link preview (a `discord:component-embed` script in its `<head>`), built by `python scripts/build-discord-embeds.py`. The favicon set (`favicon.ico`, `apple-touch-icon.png`, `site.webmanifest` and the icons in `assets/img/`) is linked from every page. `bash tests/site.sh` checks both.

## Versioning

This project uses [Date Versioning](https://datevers.ing): each release is numbered by its UTC release date as `YY.MM.DD` (for example `26.10.23`), with `-1`, `-2`… for later releases the same day. See [CHANGELOG.md](CHANGELOG.md) for what changed in each release.

Work and releases happen on the `test` branch. Changes reach `staging` and then `main` (live) only through pull requests: `test` → `staging` → `main`. Release commits and tags are made on `test` (`git push origin test --tags`) and go live when the `staging` → `main` pull request is merged.

## License

This project is open source and available for use and modification. Copyright © 2026 Stux.Group.

---

*Built & Maintained by <picture><source media="(prefers-color-scheme: dark)" srcset="https://global.media.stux.dev/icon-light.png"><source media="(prefers-color-scheme: light)" srcset="https://global.media.stux.dev/icon-dark.png"><img src="https://global.media.stux.dev/icon-dark.png" height="14" alt="Stux.Dev" valign="middle"></picture> [Stux.Dev](https://stux.dev), Hosted by <picture><source media="(prefers-color-scheme: dark)" srcset="https://global.media.stuxedo.com/icon-light.png"><source media="(prefers-color-scheme: light)" srcset="https://global.media.stuxedo.com/icon-dark.png"><img src="https://global.media.stuxedo.com/icon-dark.png" height="14" alt="Stuxedo" valign="middle"></picture> [Stuxedo](https://stuxedo.com).  
Stux.Dev is a part of the <picture><source media="(prefers-color-scheme: dark)" srcset="https://global.media.stux.group/icon-light.png"><source media="(prefers-color-scheme: light)" srcset="https://global.media.stux.group/icon-dark.png"><img src="https://global.media.stux.group/icon-dark.png" height="14" alt="Stux.Group" valign="middle"></picture> Stux.Group brand of businesses.*
