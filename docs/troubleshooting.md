# Troubleshooting

Failures already met, with the cause and the fix.

## macOS

### A downloaded binary dies with `Killed: 9`

On the work Mac a release binary downloaded with curl into `$HOME` is killed with SIGKILL (exit 137), although `codesign -v` says it is valid and the same bytes run from `/tmp`. Install the tool from Homebrew instead; that is why herdr comes from Homebrew there ([ADR 0006](adr/0006-pin-herdr.md)).

### A compiled helper is killed by Endpoint Security

On the work Mac a binary built locally with `swiftc` is killed at once, from `$HOME` and from `/tmp` alike: `launchctl print` shows `last exit reason = OS_REASON_ENDPOINTSECURITY`, a shell shows exit 137. Use an interpreter Apple signs instead. `/usr/bin/swift file.swift` works but keeps about 340 MB resident, so the GlazeWM watchdog is Python run by `/usr/bin/python3`.

### GlazeWM hotkeys stop working while GlazeWM runs

macOS disables a `CGEventTap` whose callback stalls, and Windows drops a `WH_KEYBOARD_LL` hook the same way; GlazeWM 3.10.1 never re-enables it, and `wm-reload-config` does not help. IPC keeps working, so `glazewm command ...` still switches workspaces. The `glazewm-watchdog` agent on the Mac and `watchdog.ps1` on Windows notice it and restart GlazeWM; see `~/.glzr/glazewm/watchdog.log`.

### GlazeWM cannot find a script

GlazeWM runs `shell-exec` commands from `/` and does not expand `~` or `$HOME` in arguments. Go through bash: `shell-exec /bin/bash -c $HOME/.glzr/glazewm/kill-workspace.sh`. The environment does carry `HOME`.

### `brew uninstall` removed something else

`brew uninstall` also removes dependencies nothing needs any more. Check with `brew uses --installed <formula>` before uninstalling, and list what went with `brew list --versions` afterwards.

### `brew bundle` fails on a font, and `install.sh` stops

`It seems the existing Font is different from the one being installed` means the font files are already in `~/Library/Fonts`, copied there by hand. `brew install --cask --force <font cask>` puts the cask's copy over them; then rerun `install.sh`. The script runs with `set -e`, so any failed step stops everything after it: check the exit code.

### A docs page is read as instructions

The macOS file system is case-insensitive, so `docs/claude.md` is the same file as `docs/CLAUDE.md`, which Claude Code loads as instructions for that directory. Never name a docs page `claude.md`.

### `herdr` stays at an old version

It is pinned with `brew pin`, so `brew upgrade` skips it. Unpin, upgrade, pin again, and bump `shared/herdr/versions.toml` with the Nix hashes.

### The lazygit preview shows `dyld: Library not loaded`

`delta` links Homebrew's `libgit2`, and an upgrade of a library under it, such as `llhttp`, leaves the old `libgit2` bottle pointing at a dylib that is gone. `brew upgrade libgit2` installs the rebuilt bottle; `brew outdated` lists it.

## herdr

### The sidebar shows no workspace names

`[ui.sidebar.spaces]` in `mac/herdr/space-colors/sidebar.toml` shows the space-colors tokens instead of the name. The section only works together with that plugin, which is why it is appended by `install.sh` on the work Mac only ([ADR 0010](adr/0010-work-only-herdr-sidebar.md)).

### An edit to the herdr config does nothing

On the work Mac `~/.config/herdr/config.toml` is generated: rerun `install.sh`. On the Nix machines it is generated too, with the space-colors sidebar appended: switch. herdr reads one file; there is no include, only `HERDR_CONFIG_PATH`.

## Nix

### The flake does not see a new file

A flake only sees files git tracks. `git add` the file; a commit is not needed.

### `Existing file … would be clobbered`

A file home-manager never wrote is in the way and `<name>.hm-backup` already exists. Look at both, keep what matters in the repo, delete the old backup, switch again.

### The first nix-darwin switch refuses `/etc/zshrc` or `/etc/bashrc`

Rename them to `*.before-nix-darwin` as the message says and switch again.

### A setting in `rc.zsh` is overridden, or one from home-manager wins

home-manager writes its parts of `.zshrc` by order: `startup.zsh` at 510, `compinit` at 570, history at 910, `rc.zsh` at 1000, syntax highlighting at 1200, `mkAfter` at 1500. Settings in `rc.zsh` override history at 910. `ZSH_HIGHLIGHT_STYLES` must be set before syntax highlighting is sourced, which `rc.zsh` does.

### A symlink from `mkOutOfStoreSymlink` turned into a copy

`nix/home/copy-files.nix` copies with `cp -RL`, which follows links ([ADR 0002](adr/0002-copy-home-files-instead-of-symlinking.md)).

### A change to `shared/` does not reach a Nix machine

The flake reads `shared/` from its `dotfiles` input, pinned in `nix/flake.lock`, not from the checkout ([ADR 0019](adr/0019-nix-in-its-own-repo.md)). Push dotfiles and run `nix flake update dotfiles` in `nix/`, or switch with `-- --override-input dotfiles git+file:$HOME/dev/dotfiles`. A new file in `shared/` must be `git add`ed for the override to see it.

## CI

### `NAR hash mismatch in input 'github:kremeshnoi/dotfiles/…'`

Nix 2.34 and 2.35 hash the dotfiles input differently. nix-config CI installs the Nix the machines run, 2.34.9, through `install_url`. When the machines move to a new Nix, change `install_url` in both nix-config workflows and run `nix flake update dotfiles`.

### `Failed to fetch git repository 'ssh://git@github.com/…'`

The runner has no SSH key. The dotfiles workflow rewrites `ssh://git@github.com/` and `git@github.com:` to https before `nix`. A new workflow needs the same step, and a new submodule has to be public.

## git

### A commit carries the work email

On the work Mac the global git email is the work one, while these repos are committed with the personal one. Commit with `GIT_AUTHOR_EMAIL=alexander.kremeshnoi@gmail.com GIT_COMMITTER_EMAIL=alexander.kremeshnoi@gmail.com` there, or set it per repo with `git config user.email`.
