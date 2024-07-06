Welcome to the config-i3 wiki!

- [Installation](##Installation)
- [Requirements](##Requirements)
    - [NerdFonts](###NerdFonts)
    - [i3 Blocks](###i3-Blocks)

# i3-wm 
## Installation
```bash
sudo apt install i3 
```
## Config file
- Path: `~/.config/i3/config`
- Repo: https://github.com/liuminhaw/config-i3
### Setup
Create a git worktree at config path
```bash
git worktree add ~/.config/i3
```

## Requirements
### NerdFonts
https://www.nerdfonts.com/

Any NerdFonts could work, it is what I preferred
- IntoneMonoNerdFont
- FiraCode
### i3 Blocks
https://github.com/vivien/i3blocks
- config file: https://github.com/liuminhaw/tool-settings/tree/master/i3blocks
### Screenshots
Install `maim`, `xclip`, `xdotool` for screenshot binding
### Screen brightness
Install `brightnessctl` for function key adjustment
### fcitx5
For chinese input method
- `fcitx5` package
- `fctix5-chewing` package

