# Customization

All customization is done by editing `~/.config/starship.toml`. See the [Starship documentation](https://starship.rs/config/) for the full list of available options.

## Color palette

Replace any hex values in `[palettes.brei0x]` to change the theme colors globally:

```toml
[palettes.brei0x]
blue   = '#4668a6'
green  = '#4E9A06'
yellow = '#C4A000'
red    = '#A63D40'
gray   = '#3e4451'
muted  = '#5c6370'
white  = '#abb2bf'
black  = '#282c34'
```

See [Color Palette](Color-Palette) for the full reference.

## Directory substitutions

Add folder icon substitutions under `[directory.substitutions]`:

```toml
[directory.substitutions]
'Work'         = '󰠮 '
'Desktop'      = '󰇄 '
'Videos'       = '󰕧 '
'Games'        = '󰊖 '
'Dropbox'      = '󰇣 '
'Google Drive' = '󰊶 '
```

## Show username always

By default, the username is only shown for root users or SSH sessions. To always show it:

```toml
[username]
show_always = true
```

## Show hostname always

By default, the hostname is only shown over SSH. To always show it:

```toml
[hostname]
ssh_only = false
```

## Switch to 12-hour time format

```toml
[time]
time_format = '%I:%M %p'  # e.g., 09:07 PM
```

## Disable a module

Set `disabled = true` on any module you don't want:

```toml
[memory_usage]
disabled = true

[time]
disabled = true
```
