# dotfiles

Personal Linux dotfiles covering **zsh (zinit)**, **tmux**, **starship**, **ghostty**, and **pipewire**.

## Contents

| Component | Path | Description |
|---|---|---|
| zsh | `zsh/.zshrc`, `.zshrc` | zinit plugin manager: syntax highlighting, autosuggestions, fzf-tab, zsh-vi-mode, git/sudo plugins |
| tmux | `tmux/.config/tmux/tmux.conf` | Plugins: sensible, vim-navigator, yank, catppuccin theme, prefix `C-s`, vi mode |
| starship | `starship.toml`, `starship/.config/starship.toml` | Cross-shell prompt |
| ghostty | `ghostty/.config/ghostty/config` | Ghostty terminal configuration |
| pipewire | `pipewire/.config/pipewire/pipewire-pulse.conf` | pipewire-pulse audio configuration |
| motd | `motd.zsh` | Message of the day |

## Installation

Clone and symlink manually (there is no automated installer):

```bash
git clone https://github.com/maybeenang/dotfiles.git ~/dotfiles
ln -s ~/dotfiles/zsh/.zshrc ~/.zshrc
ln -s ~/dotfiles/tmux/.config/tmux ~/.config/tmux
ln -s ~/dotfiles/starship/.config/starship.toml ~/.config/starship.toml
ln -s ~/dotfiles/ghostty/.config/ghostty ~/.config/ghostty
ln -s ~/dotfiles/pipewire/.config/pipewire ~/.config/pipewire
```

zinit clones itself the first time zsh starts.

## Key tmux Bindings

- Prefix: `C-s`
- Reload config: `prefix + r`
- Pane navigation: `prefix + h/j/k/l` (vi mode)
- Pane resize: `M-Left` / `M-Right`

## License

No license declared. Personal configuration, feel free to use it as a reference.
