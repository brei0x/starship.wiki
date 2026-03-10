# Installation

## Requirements

- [Starship](https://starship.rs/) installed and configured in your shell
- A [Nerd Font](https://www.nerdfonts.com/) installed and set as your terminal font
  - Recommended: FiraCode Nerd Font or JetBrainsMono Nerd Font
- Supported shells: Bash, Zsh, Fish, PowerShell

### Install Starship

```bash
curl -sS https://starship.rs/install.sh | sh
```

Then add the init line to your shell config:

```bash
# ~/.zshrc or ~/.bashrc
eval "$(starship init zsh)"   # Zsh
eval "$(starship init bash)"  # Bash
```

## Method 1: Direct download

```bash
# Using curl
curl -o ~/.config/starship.toml https://raw.githubusercontent.com/brei0x/starship/main/starship.toml

# Or using wget
wget -O ~/.config/starship.toml https://raw.githubusercontent.com/brei0x/starship/main/starship.toml
```

## Method 2: Git clone

```bash
# Clone the repository
git clone https://github.com/brei0x/starship.git

# Copy the configuration file
cp starship/starship.toml ~/.config/starship.toml
```

## Verify installation

Restart your terminal or source your shell config, then check that the prompt renders correctly. If icons appear as squares or question marks, make sure your terminal is configured to use a Nerd Font.

```bash
# Preview the config without applying it
STARSHIP_CONFIG=./starship.toml starship print-config --default false
```
