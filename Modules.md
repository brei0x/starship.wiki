# Modules

## Layout

```
Line 1 left:  [OS] [User] [Directory] [Git branch] [Git status] [Languages, Terraform, Docker] [Hostname] [Duration]
Line 1 right: [Memory] [Time]
Line 2:       [Character]
```

Each colored group only appears when it has something to show: no git segment outside a repository, no language outside a project.

## Line 1, left

| Module | Description |
|--------|-------------|
| **OS** | Icon of the operating system (43 supported) |
| **Username** | Shown for root (red background), in SSH sessions and when you are not the login user; hidden otherwise |
| **Directory** | Up to three path components, counted from the repository root inside git, with `…/` when truncated; a red lock (nf-fa-lock) when read-only; folder icons (see below) |
| **Git branch** | Branch name |
| **Git status** | `!` modified, `+` staged, `?` untracked, `` (nf-oct-trash) deleted, `↑n` ahead, `↓n` behind, `↕↑a↓b` diverged |

Then, in the yellow segment, one entry per detected language or tool:

| Module | Description |
|--------|-------------|
| **C** | C compiler version |
| **Rust** | Rust toolchain version |
| **Go** | Go version |
| **Node.js** | Node.js version |
| **PHP** | PHP version |
| **Java** | Java version |
| **Kotlin** | Kotlin version |
| **Haskell** | GHC version |
| **Python** | Python version and virtualenv name |
| **Ruby** | Ruby version |
| **.NET** | .NET SDK version |
| **Swift** | Swift version |
| **Scala** | Scala version |
| **Dart** | Dart version |
| **Lua** | Lua version |
| **R** | R version |
| **Perl** | Perl version |
| **Elixir** | Elixir version |
| **Julia** | Julia version |
| **Terraform** | Terraform version |
| **Docker context** | Current context (nf-linux-docker icon), in folders with a Dockerfile or compose file, when it is not `default` |

| Module | Description |
|--------|-------------|
| **Hostname** | Always shown, full name, after a globe (nf-cod-globe); an SSH icon (nf-md-ssh) precedes it in SSH sessions |
| **Command duration** | Time taken by the last command when it ran over 2 seconds; a desktop notification after 10 minutes |

## Line 1, right

| Module | Description |
|--------|-------------|
| **Memory usage** | RAM usage as a percentage |
| **Time** | Current time, `HH:MM` (see [Customization](Customization) for 12-hour) |

## Line 2

| Module | Description |
|--------|-------------|
| **Character** | Muted `❯` after a success, red `❯` after a failure; `❮` in vim normal mode (blue) and replace or visual mode (yellow) |

Multi-line input continues with a muted `❯❯`.

## Directory substitutions

These folders are replaced with icons in the path:

| Folder | Icon | Nerd Font name |
|--------|------|----------------|
| `~` (home) | `` | nf-fa-house |
| `Developer` | `󰲋` | nf-md-application_brackets |
| `Documents` | `󰈙` | nf-md-file_document |
| `Downloads` | `` | nf-fa-download |
| `Music` | `` | nf-fa-music |
| `Pictures` | `` | nf-fa-picture_o |

The icons only render in a browser that has a Nerd Font; the names let you find them in the [cheat sheet](https://www.nerdfonts.com/cheat-sheet).

To add your own, see [Customization](Customization).
