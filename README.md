# FkeNitro

**A BetterDiscord plugin with a settings panel for building custom profile text** — profile picture, banner, theme colors, avatar decorations, profile effects, nameplates, profile frames and display name styles. Your choices are saved automatically.

[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0078D6)](#compatibility)
[![Requires](https://img.shields.io/badge/requires-BetterDiscord-7289DA)](#compatibility)
[![License](https://img.shields.io/badge/license-MIT-brightgreen)](LICENSE)
[![Website](https://img.shields.io/badge/website-GitHub%20Pages-7c6cff)](https://jajkea.github.io/FkeNitro/)
[![Latest Release](https://img.shields.io/github/v/release/Jajkea/FkeNitro)](https://github.com/Jajkea/FkeNitro/releases/latest)

> **Heads up:** modifying the Discord client is against Discord's Terms of Service. You use FkeNitro at your own risk. FkeNitro is not affiliated with or endorsed by Discord Inc. or BetterDiscord. See the [Disclaimer](#disclaimer).

---

## Table of Contents

- [About](#about)
- [Features](#features)
- [Download](#download)
- [Installation](#installation)
- [How to Uninstall](#how-to-uninstall)
- [Configuration](#configuration)
- [Frequently Asked Questions](#frequently-asked-questions)
- [Troubleshooting](#troubleshooting)
- [Compatibility](#compatibility)
- [Disclaimer](#disclaimer)
- [Contributing](#contributing)
- [Security](#security)
- [Changelog](#changelog)
- [License](#license)

---

## About

FkeNitro is a [BetterDiscord](https://betterdiscord.app/) plugin that adds a settings panel for building custom Discord profile text — the kind of profile customization normally reserved for Discord Nitro. Instead of editing raw text blocks by hand, you pick your options in the plugin's UI (with live previews where it makes sense) and FkeNitro generates the blocks for you to paste into your **About Me** and **Custom Status**.

A Windows installer is provided so you don't have to install BetterDiscord and the plugin manually — it handles both steps for you.

The project also has a landing page, published via GitHub Pages, at **[jajkea.github.io/FkeNitro](https://jajkea.github.io/FkeNitro/)**.

## Features

Everything lives in one settings panel inside Discord:

| Option | What it does |
|---|---|
| **Profile picture** | Paste an Imgur link and see a live preview. |
| **Banner** | Static or animated, with a live preview. |
| **Theme colors** | Two colors for your profile gradient. |
| **Avatar decorations** | Searchable catalog, kept up to date. |
| **Profile effects** | Browse and pick by name. |
| **Nameplates** | Shown behind your name in lists and DMs. |
| **Profile frames** | Pick a frame and copy the generated block. |
| **Name styles** | 14 fonts, 7 effects, and custom colors. |

Built-in how-to text is shown under every option in the settings panel, and your choices are saved automatically when you close the settings.

## Download

<details>
<summary><strong>Windows installer (recommended)</strong></summary>

Download the latest installer from the **[GitHub Releases page](https://github.com/Jajkea/FkeNitro/releases/latest)**, or use the direct link below (always points to the newest release):

```
https://github.com/Jajkea/FkeNitro/releases/latest/download/FkeNitro-Setup.exe
```

- Windows 10/11
- Free
- No admin rights needed

</details>

## Installation

<details>
<summary><strong>Step-by-step install guide</strong></summary>

1. **Download and run the installer.**
   If Windows SmartScreen warns you, click **More info**, then **Run anyway**. It is unsigned because code-signing certificates cost money.
2. **Click through the wizard.**
   It closes Discord, downloads BetterDiscord from its official release, and adds the plugin.
3. **Enable the plugin.**
   Open Discord, go to **Settings › BetterDiscord › Plugins**, and turn on **FkeNitro**.
4. **Build your profile.**
   Click the plugin's settings cog, choose your options, press **Copy**, and paste the blocks into your **About Me** and **Custom Status**.

See [docs/INSTALLATION.md](docs/INSTALLATION.md) for the same steps with more detail.

</details>

## How to Uninstall

<details>
<summary><strong>Removing FkeNitro</strong></summary>

Go to **Windows Settings › Apps › FkeNitro › Uninstall**. The uninstaller also restores Discord to its original (non-modified) state.

See [docs/UNINSTALLATION.md](docs/UNINSTALLATION.md) for details.

</details>

## Configuration

<details>
<summary><strong>Where your settings live</strong></summary>

All configuration happens inside the plugin's settings panel (**Discord Settings › BetterDiscord › Plugins › FkeNitro**, gear icon). There is no separate config file to edit by hand — every option listed under [Features](#features) is set from that panel, and choices are saved automatically by BetterDiscord when you close the settings.

Settings are stored **locally** by BetterDiscord. Nothing is uploaded anywhere.

</details>

## Frequently Asked Questions

<details>
<summary>Who can see my profile?</summary>

Only you and people who run the 3y3 viewer mod. Everyone else just sees invisible text — Discord's servers can't render these features for other people.

</details>

<details>
<summary>Does Discord updating break it?</summary>

Sometimes a Discord update removes the connection to BetterDiscord. Run the installer again and it's back.

</details>

<details>
<summary>How do I uninstall?</summary>

**Windows Settings › Apps › FkeNitro › Uninstall.** It also restores Discord to its original state.

</details>

<details>
<summary>Are my passwords or account touched?</summary>

No. Everything runs on your PC, in your own user folders. The plugin only generates text for you to copy. The full source is in this repository.

</details>

<details>
<summary>Where do my settings go?</summary>

They are stored locally by BetterDiscord. Nothing is uploaded anywhere.

</details>

More questions and answers are tracked in [docs/FAQ.md](docs/FAQ.md).

## Troubleshooting

<details>
<summary><strong>Common issues</strong></summary>

See [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) for steps to take if:

- Windows SmartScreen blocks the installer
- The plugin doesn't appear in BetterDiscord's plugin list
- A Discord update seems to have disabled the plugin
- Pasted profile text doesn't render for you

If your issue isn't covered there, please [open an issue](../../issues/new/choose).

</details>

## Compatibility

- **OS:** Windows 10/11
- **Requires:** [BetterDiscord](https://betterdiscord.app/) (installed automatically by the FkeNitro installer if it isn't already present)
- **Client:** Discord desktop app (BetterDiscord does not run on the browser or mobile clients)

## Disclaimer

Modifying the Discord client is against Discord's Terms of Service, and using client modifications like BetterDiscord carries an inherent risk to your account. **You use FkeNitro at your own risk.**

FkeNitro is not affiliated with or endorsed by Discord Inc. or BetterDiscord. Discord is a trademark of its owner.

## Contributing

Bug reports, feature requests, and pull requests are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## Security

To report a security concern, see [SECURITY.md](SECURITY.md).

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a history of notable changes.

## License

This project is licensed under the [MIT License](LICENSE).
