# federicober's dotfiles

HaaS (linux Home as a Service) files using [`chezmoi`](https://www.chezmoi.io/)

## Quick start

### macOS

Install [Homebrew](https://brew.sh/) first if it is not already available. Then
paste the following into Terminal:

```bash
brew install chezmoi
chezmoi init --apply https://github.com/federicober/dotfiles.git
exec "${SHELL:-/bin/zsh}"
```

### Linux

Make sure `curl`, `tar`, and `unzip` are installed, then paste the following
into your terminal:

```bash
sh -c "$(curl -fsLS https://get.chezmoi.io)" -- init --apply https://github.com/federicober/dotfiles.git
exec "${SHELL:-/bin/sh}"
```

`chezmoi init --apply` will ask for your email address, preferred shell, and
whether to install NVM and pyenv. It then applies the dotfiles, including Oh My
Zsh, its configured plugins, Oh My Posh, Neovim, and the JetBrains Mono and
Meslo Nerd Fonts, Herdr with the Herdr Reviewr plugin, and Codex CLI. Restarting
the shell makes the new prompt available immediately. On macOS, it also installs iTerm2 and adds a **Dotfiles** profile
that uses JetBrains Mono Nerd Font; select it as iTerm2's default profile. Oh
My Posh and Neovim are provisioned through Homebrew on macOS and Linuxbrew
where available. Oh My Posh and Herdr use their official installers;
Neovim uses a rootless user-local install under `~/.local` on other Linux
distributions. Codex CLI uses Homebrew on macOS and npm on Linux.

The font installer works on macOS and Linux, but terminal font selection is a
per-terminal setting: select **JetBrainsMono Nerd Font** or **Meslo LGM NF** in
your terminal preferences to render Oh My Posh icons correctly.

For other package managers or installation methods, see the official
[chezmoi installation guide](https://www.chezmoi.io/install/), [Oh My Posh
macOS guide](https://ohmyposh.dev/docs/installation/macos), and [Oh My Posh
Linux guide](https://ohmyposh.dev/docs/installation/linux).

## Setup

The dotfiles main setup configures [Oh My ZSH](https://ohmyz.sh/) and  Oh My Posh

### Oh My Posh

To better develop the OhMyPosh config, you can use the following command to enable live reloading of the chezmoi version of the config file.

```bash
eval "$(oh-my-posh init zsh --config private_dot_config/omp/config.toml)"
```

## Notes on external files

The following objects are installed from external files.
For more info, check the `.chezmoiexternal.toml` file.

### Additional external files

Additional external files can be added by adding the following section in your `~/.config/chezmoi/chezmoi.toml`:

```toml
[[data.external]]
directory=".shrc.d/extra"
remote="git@github.com/federicober/more_dot_files.git"
```

Note that you can add this section several times.
