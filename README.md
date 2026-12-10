# Dotfiles

Collection of configuration files for tools I use regularly.

## Install

```sh
git clone https://github.com/waltz/dotfiles ~/Code/dotfiles
~/Code/dotfiles/install.sh
```

`install.sh` links every file under `home/` into `~`, then every file under `darwin/` or `linux/` for the current OS. Files it would replace are moved to `~/.dotfiles-backup/<timestamp>/`. Re-run it after pulling.

## Machine-specific settings

Keep secrets and per-machine values in `~/.zshrc_local` with mode `600`. `.zshrc` sources it last. It is never committed.
