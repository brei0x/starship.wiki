# Color Palette

The theme uses a custom `brei0x` palette of muted tones inspired by One Dark.

## Colors

| Name   | Hex       | Used for |
|--------|-----------|----------|
| Blue   | `#4668a6` | Directory, time, vim normal mode |
| Green  | `#4E9A06` | Git branch and status |
| Yellow | `#C4A000` | Languages, Terraform, Docker context, vim replace and visual modes |
| Red    | `#A63D40` | Root user, read-only lock, prompt after a failed command |
| Gray   | `#3e4451` | OS icon, hostname, memory usage |
| Muted  | `#5c6370` | Fill line, prompt after a success, continuation prompt |
| White  | `#abb2bf` | Text on gray, background of the user segment |
| Black  | `#282c34` | Text on colored backgrounds |

## TOML definition

```toml
[palettes.brei0x]
blue = '#4668a6'
green = '#4E9A06'
yellow = '#C4A000'
red = '#A63D40'
gray = '#3e4451'
muted = '#5c6370'
white = '#abb2bf'
black = '#282c34'
```

Every module refers to these names, never to raw hex codes, so editing `[palettes.brei0x]` in `~/.config/starship.toml` recolors the whole theme.
