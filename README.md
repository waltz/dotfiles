# Dotfiles

Collection of configuration files for tools I use regularly.

## Install

```sh
git clone https://github.com/waltz/dotfiles ~/Code/dotfiles
~/Code/dotfiles/bin/setup
```

Files have plain names (`zshrc`, `gitconfig`, ...). `bin/setup` symlinks each one to its dotted location in `~`, so adding a file means adding a `link` line there. It runs on macOS and Linux; macOS-only steps, including the `Brewfile`, live in its `darwin` block. Files it would replace are moved to `~/.dotfiles-backup/<timestamp>/`. The script is idempotent; re-run it after pulling.

## Machine-specific settings

Keep secrets and per-machine values in `~/.zshrc_local` with mode `600`. `zshrc` sources it last. It is never committed.
