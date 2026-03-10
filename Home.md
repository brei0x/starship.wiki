# Brei0x Starship Theme — Wiki

A clean and professional Starship prompt theme inspired by Powerlevel10k, featuring a two-line layout with rich information and a custom color palette.

## Navigation

| Page | Description |
|------|-------------|
| [Installation](Installation) | Installation methods and requirements |
| [Modules](Modules) | All prompt modules and their descriptions |
| [Color Palette](Color-Palette) | Theme color palette and hex values |
| [Customization](Customization) | How to personalize the theme |
| [Development](Development) | Validation, formatting, and contribution guide |

## Quick Start

```bash
curl -o ~/.config/starship.toml https://raw.githubusercontent.com/brei0x/starship/main/starship.toml
```

Then restart your shell. See [Installation](Installation) for full details and requirements.

## Features

- Two-line prompt with powerline-style segments
- OS detection with icons for 40+ operating systems
- Git integration with branch name and status
- Multi-language support for 20+ programming languages and tools
- System monitoring with memory usage percentage
- SSH hostname display
- Command duration tracking
- Vim mode indicators (normal, replace, visual)
- Read-only directory indicator
- Smart path truncation with folder icon substitutions
- Custom `brei0x` color palette

## Layout Overview

```
[OS] [User] [Directory] [Git] [Languages] [Hostname] [Duration]       [Memory] [Time]
[Character]
```

**Requirements**: A [Nerd Font](https://www.nerdfonts.com/) must be installed and configured in your terminal for icons to render correctly.
