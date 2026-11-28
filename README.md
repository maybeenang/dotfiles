# dotfiles

Konfigurasi dotfiles pribadi untuk lingkungan Linux — mencakup **zsh (zinit)**, **tmux**, **starship**, **ghostty**, dan **pipewire**.

## Isi

| Komponen | Path | Deskripsi |
|---|---|---|
| zsh | `zsh/.zshrc`, `.zshrc` | Plugin manager zinit: syntax-highlighting, autosuggestions, fzf-tab, zsh-vi-mode, git/sudo plugin |
| tmux | `tmux/.config/tmux/tmux.conf` | Plugin: sensible, vim-navigator, yank, catppuccin theme, prefix `C-s`, vi-mode |
| starship | `starship.toml`, `starship/.config/starship.toml` | Prompt cross-shell |
| ghostty | `ghostty/.config/ghostty/config` | Konfigurasi terminal Ghostty |
| pipewire | `pipewire/.config/pipewire/pipewire-pulse.conf` | Konfigurasi audio pipewire-pulse |
| motd | `motd.zsh` | Message of the day |

## Instalasi

Clone dan symlink manual (tidak ada installer otomatis):

```bash
git clone https://github.com/maybeenang/dotfiles.git ~/dotfiles
ln -s ~/dotfiles/zsh/.zshrc ~/.zshrc
ln -s ~/dotfiles/tmux/.config/tmux ~/.config/tmux
ln -s ~/dotfiles/starship/.config/starship.toml ~/.config/starship.toml
ln -s ~/dotfiles/ghostty/.config/ghostty ~/.config/ghostty
ln -s ~/dotfiles/pipewire/.config/pipewire ~/.config/pipewire
```

zinit akan meng-clone dirinya sendiri saat zsh pertama kali dijalankan.

## Tombol Penting (tmux)

- Prefix: `C-s`
- Reload config: `prefix + r`
- Navigasi pane: `prefix + h/j/k/l` (vi-mode)
- Resize pane: `M-Left` / `M-Right`

## Lisensi

Tidak ada lisensi yang dideklarasikan — konfigurasi pribadi, gunakan dengan bebas sebagai referensi.
