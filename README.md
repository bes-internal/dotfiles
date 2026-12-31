# dotfiles

## Install

```bash
curl -fsSL https://xn--txe.net/init | bash -
```

## Update

If installed with `git` (default when `git` is available):

```bash
dfm umi && exec "$SHELL" -l
```

- `dfm updates` — preview incoming commits without applying them;
- `dfm umi` (`updatemergeandinstall`) — fetches updates, merges `origin/main`, and re-runs `dfm install`;
- if you have local commits in `~/dotfiles-main`, pass `--merge` or `--rebase` (e.g. `dfm umi --rebase`);
- `exec "$SHELL" -l` reloads your shell so updated `.shellrc.load` and `.inputrc` take effect.

If installed from an archive (without `git`), or for a clean reinstall, simply re-run the install command:

```bash
curl -fsSL https://xn--txe.net/init | bash - && exec "$SHELL" -l
```

## Prerequisites

The install script does not install system packages. Make sure the following are already available:

- `bash` and `curl` (or `wget`) — to download and run `init`;
- `perl` (with core modules, including `Pod::Usage`) — required by the bundled `dfm` manager;
- `git` *(recommended — enables updating dotfiles via `dfm umi`)*, or `tar` + `gzip`, or `unzip` — to fetch the repository files.

## What happens after running the command

1. The `init` script is downloaded and executed.
2. The repository is cloned with `git` (or downloaded as an archive into a temporary directory) and moved into `~/dotfiles-main`.
3. `~/dotfiles-main/dfm` is marked executable and `~/dotfiles-main/dfm install --verbose` is run:
   - symlinks for dotfiles in the repository are created in `$HOME` (respecting `skip`/`recurse` rules in `.dfminstall`);
   - any existing files are backed up to `~/.backup` first;
   - `. $HOME/.shellrc.load` is appended to your shell's rc file (`~/.bashrc`, `~/.zshrc`, or `~/.profile` for bash on macOS).
4. Reload your shell (e.g. `exec "$SHELL" -l`) to apply the prompt, aliases, and environment settings.

## About `dfm`

Symlink installation and management is handled by a locally bundled copy of `dfm` (**Dotfiles Manager**, `v0.7.4`), authored by Nate Jones (`nate@endot.org`), licensed under the Artistic License 2.0.

- Upstream repository: https://github.com/justone/dfm
- Local difference from upstream `v0.7.4`: `run_dfm` adds a `|| 'bash'` fallback when `SHELL` is unset (`basename( $ENV{SHELL} || 'bash' )`).
