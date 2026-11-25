# Development

The theme is one file, `starship.toml`. The repository also holds the screenshot tooling (`scripts/`) and the CI (`.github/`). This page is the runbook: every command and process lives here, the README only links to it.

## Architecture

`format` sets the segment order. Segments are chained with powerline separators (``, ``) whose colors match the neighboring segments, and every color comes from the `brei0x` palette at the bottom of the file.

- **Line 1, left**: OS, username, directory, git, languages with Terraform and Docker, hostname (SSH only), duration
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
STARSHIP_CONFIG=./starship.toml starship print-config > /dev/null
lychee '**/*.md'
```

`taplo fmt starship.toml` fixes the formatting.

### Prompt tests

`scripts/test-prompt.sh` checks the theme on the machine it runs on: no Starship config warning, the hostname and the username hidden locally and shown over SSH, the username shown for root (or an elevated Windows shell), the OS symbol, and the prompt drawn by every installed shell among bash, zsh, fish and PowerShell.

```bash
sh scripts/test-prompt.sh
```

CI runs it on `ubuntu-latest`, `macos-latest` and `windows-latest` (Git Bash), and again as root on Linux and macOS, with the same pinned Starship. Each run uploads the raw ANSI prompts as a `prompt-<OS>` artifact. Windows runners are elevated, and Starship renders an elevated token as root under the name `Administrator`, so the prompt shows a red `Administrator` there locally, as in any administrator terminal.

To try Linux locally, run it in the screenshot server image (built by `scripts/screenshots.sh`):

```bash
docker run --rm -v "$PWD:/repo:ro" brei0x-starship-ssh-server su deploy -c 'cd /tmp && sh /repo/scripts/test-prompt.sh'
```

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

It writes `docs/assets/starship-theme-brei0x-*.png` (117 columns, 2232 px wide at 2x) from `starship.toml`: one image per state (`git`, `languages`, `ssh`, `root`, `read-only`, `duration-error`, `vim`). The local states are rendered by `starship prompt` on this Mac against temporary fixtures; the git one is a scratch repository one commit ahead with modified, staged and untracked files. The `ssh` and `root` states come from a real SSH session to a throwaway Ubuntu 24.04 container named `web-01` (sshd, the pinned Linux Starship and this `starship.toml` mounted read-only), logged in as `deploy` and as `root`. Its clock follows the local time zone so every image shows the same time.

The same run writes `starship-theme-brei0x-social-preview.png` (1280x640, with 32 px rounded transparent corners) for the repository's social preview: a macOS zsh window that hops to `web-01` over SSH as `brei0x`, next to a PowerShell window, with a small gap between prompt blocks (`prompt-svg.py --block-gap`, off by default). `scripts/social-preview.py` lays them out; the Windows prompt is drawn on macOS with the Windows icon and separators (the `Prompt` CI job checks the real Windows render). GitHub has no API for it: upload it under Settings > General > Social preview.

`scripts/prompt-svg.py` turns the ANSI output into an SVG the way a terminal draws it, one cell per code point with the backgrounds sized on the powerline glyph box, and `resvg` rasterizes it with the installed font. `freeze` and the other screenshot tools lay text out proportionally, which misplaces the colored segments. Requirements on macOS:

```bash
brew install starship resvg fish
brew install --cask font-jetbrains-mono-nerd-font
```

The font must be the plain `JetBrainsMono Nerd Font`, not the `Mono` variant whose icons are shrunk to one cell. Every glyph in `starship.toml` must exist in it, or resvg warns and falls back to a system font.

A running Docker engine (OrbStack or Docker Desktop) is needed for the server states; the image `brei0x-starship-ssh-server` is built on the first run and the container is removed on exit. Time and memory change on every run, so a regeneration always produces a diff: regenerate only when the look changes.

## Releases

Every push to `main` with a green CI is tagged and released by the `release.yml` workflow of `tekalib/.workflows`. Pull requests are squash-merged, so the pull request title decides the version ([rules](https://github.com/tekalib/.workflows/blob/main/docs/REFERENCE.md#versioning)).

Dependabot patch and minor bumps merge on their own through the `brei0x-automation` App, whose key `AUTOMATION_APP_KEY` is a secret of the repository's `automation` environment, readable from `main` only.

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
