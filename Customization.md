# Customization

Edit your copy at `~/.config/starship.toml`. The [Starship documentation](https://starship.rs/config/) lists every option.

## Color palette

Change any value in `[palettes.brei0x]` to recolor the theme. See [Color Palette](Color-Palette) for where each color is used.

## Directory substitutions

Add folder icons under `[directory.substitutions]`:

```toml
[directory.substitutions]
'Work' = '󰠮 '
'Desktop' = '󰇄 '
'Videos' = '󰕧 '
```

## Always show the username

The username only appears for root and over SSH. The file already carries the toggle: under `[username]`, uncomment

```toml
show_always = true
```

## Show the hostname only over SSH

The hostname is shown on every prompt. To keep it for remote sessions only, under `[hostname]`:

```toml
ssh_only = true
```

## Switch to a 12-hour clock

Under `[time]`, uncomment the 12-hour line and remove the 24-hour one:

```toml
time_format = '%I:%M %p'  # 09:07 PM
```

## Hide the Docker context

The Docker context appears in folders with a Dockerfile or compose file when the context is not `default`. To hide it:

```toml
[docker_context]
disabled = true
```

## Disable a module

Set `disabled = true` on any module:

```toml
[memory_usage]
disabled = true
```
