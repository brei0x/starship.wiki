# Installation

## Requirements

- [Starship](https://starship.rs/) installed and initialized in your shell (Bash, Zsh, Fish or PowerShell)
- A [Nerd Font](https://www.nerdfonts.com/) set as your terminal font. The screenshots use JetBrainsMono Nerd Font; its `Mono` variant draws smaller icons.

On macOS:

```bash
brew install starship
brew install --cask font-jetbrains-mono-nerd-font
```

Elsewhere, install Starship with its script, then add the init line to your shell config:

```bash
curl -sS https://starship.rs/install.sh | sh
```

```bash
eval "$(starship init zsh)"   # ~/.zshrc
eval "$(starship init bash)"  # ~/.bashrc
starship init fish | source   # ~/.config/fish/config.fish
```

```powershell
Invoke-Expression (&starship init powershell)  # $PROFILE
```

## Method 1: direct download

```bash
curl -fsSL --create-dirs -o ~/.config/starship.toml https://raw.githubusercontent.com/brei0x/starship/main/starship.toml
```

To pin a version instead of following `main`, replace `main` with a [release](https://github.com/brei0x/starship/releases) tag:

```bash
curl -fsSL --create-dirs -o ~/.config/starship.toml https://raw.githubusercontent.com/brei0x/starship/v1.1.2/starship.toml
```

## Method 2: git clone

```bash
git clone https://github.com/brei0x/starship.git
cp starship/starship.toml ~/.config/starship.toml
```

## Check the installation

Open a new terminal. If icons appear as squares or question marks, your terminal is not using a Nerd Font.

To check that the file parses before switching to it:

```bash
STARSHIP_CONFIG=./starship.toml starship print-config > /dev/null
```
