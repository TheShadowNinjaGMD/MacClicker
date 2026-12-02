# MacClicker

<!-- badges:begin -->
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![Top language](https://img.shields.io/github/languages/top/TheShadowNinjaGMD/MacClicker)
[![Stars](https://img.shields.io/github/stars/TheShadowNinjaGMD/MacClicker?style=flat)](https://github.com/TheShadowNinjaGMD/MacClicker/stargazers)
<!-- badges:end -->

> MacClicker: an open-source macOS app written in Swift.

## Overview

Completely made in ``` Swift & SwiftUI ```

<!-- features:begin -->
## Key Features

- **Mouse auto-clicker**: Repeated left, right or middle clicks at the pointer position.
- **Key repeater**: Repeat a single key or one of 44 system keys (Space, Enter, arrows, keypad, F1–F20), with optional modifiers.
- **1–500 clicks per second**: Whole-number rate; default 12.
- **Humanised timing**: Gaussian jitter on the interval (strength 0–1, default 0.18) so clicks are not perfectly even.
- **Press duration**: Choose how long each click or key stays down, from 1 ms to 1 s.
- **Global hotkeys**: Control + Option + Space starts/stops; Control + Option + Escape is an emergency stop. Both can be re-recorded.
- **Safety limits**: Stop after a set number of clicks or a set time, and automatically when the pointer reaches the screen edge.
- **Presets**: Save, rename and switch named presets; ships with a "Balanced Tap" preset.
- **Lock to an app**: Stops automatically when the chosen app is no longer the front window.
- **Alternating macro**: Alternate left and right clicks, or interleave an Enter press for keyboard targets.
- **Menu bar status**: Shows whether it is running; closing the window keeps it in the menu bar.
- **Guided setup**: A first-run helper walks you through granting Accessibility access.

### Requirements

Needs the **Accessibility** permission to send clicks and key presses; the first-run helper walks you through it.
<!-- features:end -->

## Tech Stack

- Swift (Xcode)

## Installation

<!-- brew:begin -->
### Homebrew

```bash
brew tap theshadowninjagmd/tap
brew install --cask macclicker
```
<!-- brew:end -->

### Build from source

Requires macOS and Xcode.

```bash
git clone https://github.com/TheShadowNinjaGMD/MacClicker.git
cd MacClicker
```

## Contributing

Issues and pull requests are welcome. For larger changes, please open an issue first to discuss what you would like to change.

<!-- license:begin -->
## License

Released under the [MIT License](LICENSE).
<!-- license:end -->

<!-- more-projects:begin -->
## Check Out My Other Projects

| Project | Type |
|---|---|
| [SwiftNote](https://github.com/TheShadowNinjaGMD/SwiftNote) | macOS app |
| [Timely.app](https://github.com/TheShadowNinjaGMD/Timely.app) | Web app |
| [cobra-chess](https://github.com/TheShadowNinjaGMD/cobra-chess) | Chess tool |
| [Focus-Shade](https://github.com/TheShadowNinjaGMD/Focus-Shade) | macOS app |
| [remindersmenubar](https://github.com/TheShadowNinjaGMD/remindersmenubar) | macOS app |
| [All projects](https://theshadowninjagmd.github.io/) | Portfolio |
<!-- more-projects:end -->
