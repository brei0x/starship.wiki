# Modules

## Layout

```
Line 1 Left:  [OS] [User] [Directory] [Git Branch] [Git Status] [Languages] [Hostname] [Duration]
Line 1 Right: [Memory] [Time]
Line 2:       [Character]
```

## Left Side (Line 1)

| Module | Description |
|--------|-------------|
| **OS** | Detects and displays your operating system icon (40+ OS supported) |
| **Username** | Shows current user; red background for root |
| **Directory** | Smart path truncation with read-only lock indicator |
| **Git Branch** | Current branch name with icon |
| **Git Status** | Ahead/behind/diverged/modified/staged indicators |
| **C** | C compiler version |
| **Rust** | Rust toolchain version |
| **Go** | Go version |
| **Node.js** | Node.js version |
| **PHP** | PHP version |
| **Java** | Java version |
| **Kotlin** | Kotlin version |
| **Haskell** | GHC version |
| **Python** | Python version and virtualenv |
| **Ruby** | Ruby version |
| **C#/.NET** | .NET SDK version |
| **Swift** | Swift version |
| **Scala** | Scala version |
| **Dart** | Dart version |
| **Lua** | Lua version |
| **R** | R version |
| **Perl** | Perl version |
| **Elixir** | Elixir version |
| **Julia** | Julia version |
| **Terraform** | Terraform version |
| **Hostname** | SSH hostname with icon (SSH sessions only) |
| **Command Duration** | Execution time of long-running commands |

## Right Side (Line 1)

| Module | Description |
|--------|-------------|
| **Memory Usage** | RAM usage as a percentage |
| **Time** | Current time in `HH:MM` format (configurable) |

## Line 2

| Module | Description |
|--------|-------------|
| **Character** | Prompt symbol: green on success, red on error; adapts to vim normal/replace/visual modes |

## Directory Substitutions

The following folders are replaced with icons for a cleaner path display:

| Folder | Icon |
|--------|------|
| `~` (Home) | `󰋜` |
| `Developer` | `󰲋` |
| `Documents` | `󰈙` |
| `Downloads` | `󰇚` |
| `Music` | `󰎈` |
| `Pictures` | `󰋩` |

You can add more substitutions — see [Customization](Customization).
