# Development

The theme is one file, `starship.toml`. The repository also holds the screenshot tooling (`scripts/`) and the CI (`.github/`). This page is the runbook: every command and process lives here, the README only links to it.

## Architecture

`format` sets the segment order. Segments are chained with powerline separators (``, ``) whose colors match the neighboring segments, and every color comes from the `brei0x` palette at the bottom of the file.

- **Line 1, left**: OS, username, directory, git, languages with Terraform and Docker, hostname, duration
- **Line 1, right**: memory, time, after a `$fill` line
- **Line 2**: the prompt character (success, error, vim modes)

| Section | Purpose |
|---------|---------|
| `format` | Segment order and separators |
| `[os.symbols]` | Icons for 40+ operating systems |
| `[directory.substitutions]` | Folder icons |
| Language modules (`[c]`, `[rust]`, ...) | All share the same format |
| `[palettes.brei0x]` | The eight theme colors |

## Local checks

CI runs these on every pull request with pinned versions: taplo 0.10.0 and Starship v1.27.0. Homebrew may install newer ones, which is fine unless a check disagrees with CI.

```bash
brew install taplo starship lychee
```

<details>
<summary>Linux and Windows</summary>

```bash
cargo install taplo-cli --locked --version 0.10.0
curl -sS https://starship.rs/install.sh | sh -s -- --version v1.27.0
```

```powershell
scoop install taplo starship lychee
```

</details>

```bash
taplo check starship.toml
taplo fmt --check starship.toml
STARSHIP_CONFIG=./starship.toml starship print-config --default false
lychee '**/*.md'
```

`taplo fmt starship.toml` fixes the formatting.

### Workflow audit

CI also audits `.github/` with [zizmor](https://docs.zizmor.sh/), which `tekalib/.workflows` requires to stay free of findings. With a token, the online audits (impostor commits, tag and SHA mismatches) run too:

```bash
GH_TOKEN=$(gh auth token) pipx run zizmor==1.31.1 .github
```

The tool versions are pinned in the `env` block of `.github/workflows/ci.yml`, with the SHA-256 of each download. Dependabot cannot bump them: update the version and the checksum together.

## Screenshots

The README images are generated, never captured by hand:

```bash
sh scripts/screenshots.sh
```

It writes `screenshots/starship-theme-brei0x-*.png` (117 columns, 2232 px wide at 2x) from `starship.toml`: one `preview` sequence and one image per state (`home`, `git`, `languages`, `ssh`, `read-only`, `duration-error`, `vim`). Every state is rendered by `starship prompt` against temporary fixtures, so no real shell, repository or server is involved. The git state is a scratch repository one commit ahead with modified, staged and untracked files, the SSH state sets `SSH_CONNECTION`, and the hostname is rewritten to `hostname.net`.

`scripts/prompt-svg.py` turns the ANSI output into an SVG the way a terminal draws it, one cell per code point with the backgrounds sized on the powerline glyph box, and `resvg` rasterizes it with the installed font. `freeze` and the other screenshot tools lay text out proportionally, which misplaces the colored segments. Requirements on macOS:

```bash
brew install starship resvg
brew install --cask font-jetbrains-mono-nerd-font
```

The font must be the plain `JetBrainsMono Nerd Font`, not the `Mono` variant whose icons are shrunk to one cell. Every glyph in `starship.toml` must exist in it, or resvg warns and falls back to a system font.

The root user (uid 0) cannot be reproduced this way, so it is not captured. Time and memory change on every run, so a regeneration always produces a diff: regenerate only when the look changes.

## Releases

Every push to `main` with a green CI is tagged and released by the `release.yml` workflow of `tekalib/.workflows`. The next version comes from the Conventional Commits since the last tag: `feat` gives a minor, `fix` and the other types a patch, `!` a major. Pull requests are squash-merged, so the pull request title is the commit that decides it.

Dependabot patch and minor bumps merge on their own through the `tekalib-automation` App, which needs `AUTOMATION_APP_KEY` as an Actions and a Dependabot secret.

## Contributing

1. Fork the repository and create a branch.
2. Edit `starship.toml`.
3. Run the [local checks](#local-checks).
4. If the prompt looks different, [regenerate the screenshots](#screenshots).
5. Open a pull request titled in [Conventional Commits](https://www.conventionalcommits.org/) (`fix(config): ...`, `feat(config): ...`).

## Editing this wiki

The wiki is its own git repository, not reviewed in pull requests nor checked by CI:

```bash
git clone git@github.com:brei0x/starship.wiki.git
```
