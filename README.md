# dotfiles

## Install / Update

The same command handles both fresh installation and updates:

```bash
curl -fsSL https://xn--txe.net/init | bash - && exec "$SHELL" -l
```

## Prerequisites

The install script does not install system packages. Make sure the following are already available:

- `bash` and `curl` (or `wget`) — to download and run `init`;
- `perl` (with core modules, including `Pod::Usage`) — required by the bundled `dfm` manager;
- `git` *(recommended — enables fast in-place updates via `git pull --ff-only`)*, or `tar` + `gzip`, or `unzip` — to fetch the repository files.

## What happens after running the command

1. The `init` script is downloaded and executed.
2. If `~/dotfiles-main/.git` already exists and `git` is available, `init` updates it in place (`git fetch --prune` + `git pull --ff-only`, preserving your git remote and refusing to overwrite uncommitted changes). Otherwise, the repository is cloned with `git` (or downloaded as an archive into a temporary directory) and moved into `~/dotfiles-main`.
3. `~/dotfiles-main/dfm install` is run:
   - symlinks for dotfiles in the repository are created in `$HOME` (respecting `skip`/`recurse` rules in `.dfminstall`);
   - any existing files are backed up to `~/.backup` first, and removed dotfiles are cleaned up as dangling symlinks;
   - shared Git settings are symlinked to `~/.config/git/config`, while `~/.gitconfig` is kept as a local (untracked) file so `git config --global` writes machine-specific overrides there without dirtying `~/dotfiles-main`;
   - default `htop` config is copied to `~/.config/htop/htoprc` only if missing (not symlinked, since `htop` rewrites it in place; any previous symlink into `dotfiles-main` is converted to a local copy);
   - `. $HOME/.shellrc.load` is appended to your shell's rc file (`~/.bashrc`, `~/.zshrc`, or `~/.profile` for bash on macOS).
4. `exec "$SHELL" -l` reloads your shell so the updated prompt, aliases, and `.inputrc` take effect.

## About `dfm`

Symlink installation and management is handled by a locally bundled copy of `dfm` (**Dotfiles Manager**, `v0.7.4`), authored by Nate Jones (`nate@endot.org`), licensed under the Artistic License 2.0.

- Upstream repository: https://github.com/justone/dfm
- Local difference from upstream `v0.7.4`: `run_dfm` adds a `|| 'bash'` fallback when `SHELL` is unset (`basename( $ENV{SHELL} || 'bash' )`).
