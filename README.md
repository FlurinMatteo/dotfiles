# dotfiles

Declarative system configuration for Arch Linux (`6.11-zen`), NixOS flakes, Hyprland Wayland compositor, and a sub-30ms startup Neovim setup tailored for low-level C, Rust, and eBPF development.

## Stack

- **Window Manager:** Hyprland + Waybar + custom GLSL shaders
- **Editor:** Neovim (`nvim/init.lua`) with native LSP (`clangd`, `rust-analyzer`)
- **Terminal & Multiplexer:** Alacritty + `tmux` + `zsh`

## Bootstrap

```bash
git clone [https://github.com/FlurinMatteo/dotfiles.git](https://github.com/FlurinMatteo/dotfiles.git) ~/.dotfiles
ln -s ~/.dotfiles/nvim ~/.config/nvim
```
