# dotfiles

These are my configuration files for the tools I use for development, they're setup to be used with GNU Stow.

## Installation

To install GNU Stow in Mac OS run:

```bash
brew install stow
```

Then I usually clone the repo to a `~/.dotfiles` folder:

```bash
git clone --recurse-submodules git@github.com:jorgeimo/dotfiles.git ~/.dotfiles
```

It doesn't really matter what name you choose as long as is a sub-folder of your home folder.

And with that you can now run:

```bash
stow [config]
```

Where `[config]` is the name of one of the tools I have a configuration for.

## Tools

### nvim

My configuration for nvim, you probably don't want this as is very tailored to my work, I based my config on [kickstart.nvim](https://github.com/nvim-lua/kickstart.nvim) so I would recommend looking into that instead. It lives in a submodule pointing to [jorgeimo/kickstart.nvim](https://github.com/jorgeimo/kickstart.nvim).

```bash
stow nvim
```

System dependencies that Mason and nvim-treesitter need to install everything:

```bash
brew install tree-sitter-cli   # nvim-treesitter compiles parsers with the `tree-sitter` CLI
brew install python            # django-language-server needs Python >= 3.10
brew install openjdk@21        # jdtls, java-test and java-debug-adapter need a JDK >= 21
fnm install --lts              # npm-based tools (html/css/json, TypeScript, Angular and Emmet LSPs, oxlint, oxfmt)
curl -LsSf https://astral.sh/uv/install.sh | sh   # uv, for Python projects and tools
uv tool install ty             # Python type checker / LSP (upgrade with `uv tool upgrade ty`)
```

For Typst, Mason installs the LSP (tinymist), which exports a PDF on every save. `<leader>tp` opens it in Skim:

```bash
brew install typst             # optional, `typst` CLI for templates and terminal builds
brew install --cask skim       # PDF viewer
# Make Skim reload changed files without asking
defaults write net.sourceforge.skim-app.skim SKAutoCheckFileUpdate -bool true
defaults write net.sourceforge.skim-app.skim SKAutoReloadFileUpdate -bool true
```

### zsh

```bash
stow zsh
```

#### oh-my-zsh

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

#### oh-my-posh

I use [oh-my-posh](https://ohmyposh.dev/) with its built-in `tokyonight_storm` theme as my shell prompt:

```bash
brew install jandedobbeleer/oh-my-posh/oh-my-posh
```

#### fnm

I use [fnm](https://github.com/Schniz/fnm) to manage Node.js versions. `.zshrc` loads it automatically if it's installed:

```bash
brew install fnm
fnm install --lts
```

#### zoxide

I use [zoxide](https://github.com/ajeetdsouza/zoxide) as a smarter `cd`: `z foo` jumps to the most used directory matching `foo`, and `zi foo` picks one interactively (needs [fzf](https://github.com/junegunn/fzf)). `.zshrc` expects it to be installed:

```bash
brew install zoxide fzf
```

### AeroSpace

I use [AeroSpace](https://github.com/nikitabobko/AeroSpace) as my tiling window manager, with [JankyBorders](https://github.com/FelixKratz/JankyBorders) to highlight the focused window:

```bash
brew install --cask nikitabobko/tap/aerospace
brew tap FelixKratz/formulae
brew install borders
stow aerospace
```

### rift

I'm trying [rift](https://github.com/acsandmann/rift) as an alternative to AeroSpace. The config is a port of my AeroSpace one: same keybindings, workspaces 1–9, app rules and gaps, and it starts JankyBorders too. Stop AeroSpace before starting it.

```bash
brew install acsandmann/tap/rift
brew tap FelixKratz/formulae
brew install borders
stow rift
rift service start   # installs a launchd service that also starts at login
```

Grant Accessibility on first run. rift needs "Displays have separate Spaces" turned on (the macOS default). Config changes hot-reload, except `run_on_start`, which needs `rift service restart`.

### Spaceman

I'm now trying [Spaceman](https://github.com/anomalyco/spaceman) instead of rift, with the same keybindings, workspaces and app rules. Stop AeroSpace and rift before starting it.

```bash
brew install --cask anomalyco/tap/spaceman
stow --no-folding spaceman   # links only config.toml, so Spaceman's state files stay out of the repo
open /Applications/Spaceman.app
```

Grant it access in System Settings > Privacy & Security on first run, and turn on "Launch at Login" from its menu bar icon.

### Ghostty

I use [Ghostty](https://ghostty.org/) as my terminal.

```bash
brew install --cask ghostty
stow ghostty
```

### git

```bash
stow git
```

### EditorConfig

A global [EditorConfig](https://editorconfig.org/) with my default indentation and line ending rules.

```bash
stow editorconfig
```
