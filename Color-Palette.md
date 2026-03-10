# Color Palette

The theme uses a custom `brei0x` palette with professional, muted tones inspired by the One Dark color scheme.

## Colors

| Name   | Hex       | Usage |
|--------|-----------|-------|
| Blue   | `#4668a6` | Directory, time, vim normal mode |
| Green  | `#4E9A06` | Git branch/status, success prompt |
| Yellow | `#C4A000` | Programming languages, vim replace/visual modes |
| Red    | `#A63D40` | Root user, read-only indicator, error prompt |
| Gray   | `#3e4451` | OS icon, hostname, memory usage |
| Muted  | `#5c6370` | Fill/separator background |
| White  | `#abb2bf` | Text on gray backgrounds |
| Black  | `#282c34` | Text on colored backgrounds |

## TOML definition

```toml
[palettes.brei0x]
blue   = '#4668a6'   # Navy blue
green  = '#4E9A06'   # Tango green
yellow = '#C4A000'   # Tango gold
red    = '#A63D40'   # Soft crimson
gray   = '#3e4451'   # Dark gray
muted  = '#5c6370'   # Muted gray
white  = '#abb2bf'   # Off-white
black  = '#282c34'   # Charcoal
```

To swap the entire palette, replace these values in `~/.config/starship.toml`. All modules reference palette names (e.g., `blue`, `green`) rather than raw hex codes, so a single edit to `[palettes.brei0x]` updates the whole theme.
