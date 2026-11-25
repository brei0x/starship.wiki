# Brei0x Starship Theme

A clean two-line [Starship](https://starship.rs/) prompt inspired by Powerlevel10k, with powerline segments and a muted custom palette.

![Brei0x Starship Theme prompt in zsh and PowerShell](https://raw.githubusercontent.com/brei0x/starship/main/docs/assets/starship-theme-brei0x-social-preview.png)

## Pages

| Page | Description |
|------|-------------|
| [Installation](Installation) | Requirements and installation methods |
| [Modules](Modules) | Every prompt segment, in order, and the directory icons |
| [Color Palette](Color-Palette) | Theme colors, hex values and where each one is used |
| [Customization](Customization) | Built-in toggles and common changes |
| [Development](Development) | Local checks, screenshots, releases and contributing |

## Quick start

```bash
curl -fsSL --create-dirs -o ~/.config/starship.toml https://raw.githubusercontent.com/brei0x/starship/main/starship.toml
```

Then restart your shell. See [Installation](Installation) for the requirements.

## Features

- Two-line prompt with powerline segments
- OS icon for 43 operating systems
- Git branch and status (modified, staged, untracked, deleted, ahead, behind, diverged)
- Versions of 19 languages, plus Terraform and the Docker context
- Hostname in SSH sessions only, after a globe icon
- Command duration, with a desktop notification after 10 minutes
- Memory usage and time on the right
- Prompt character that turns red after a failed command and flips in vim modes
- Read-only lock and folder icons in the path
- Custom `brei0x` color palette

## Layout

```
[OS] [User] [Directory] [Git] [Languages, Terraform, Docker] [Hostname] [Duration] ---- [Memory] [Time]
[Character]
```

A [Nerd Font](https://www.nerdfonts.com/) must be installed and set in your terminal for the icons to render.
