# desktop-stickers

Puts sticker images on the desktop background in Hyprland — one per workspace, randomly placed, randomly tilted. Stickers rotate on every reboot. They sit above the wallpaper but below all windows, and are fully click-through.

![demo placeholder](https://user-images.githubusercontent.com/placeholder/demo.gif)

## How it works

Uses `wlr-layer-shell` (the same protocol waybar uses) to render a transparent fullscreen surface on the `BOTTOM` layer. The surface has an empty input region so mouse and keyboard events pass straight through — it's not a window you can interact with. Stickers are assigned to workspaces 1–9 in order; if there are fewer stickers than workspaces the remaining workspaces get nothing. Position, size, and tilt are randomized fresh on each start.

Layer order:
```
wallpaper  (level 0)
stickers   (level 1)  ← this tool
windows
waybar     (level 2)
```

## Requirements

- Hyprland
- Python 3
- `gtk-layer-shell`
- `python-gobject`

Arch:
```bash
sudo pacman -S gtk-layer-shell python-gobject
```

## Installation

```bash
# 1. Copy the script
cp desktop-stickers ~/.local/bin/desktop-stickers
chmod +x ~/.local/bin/desktop-stickers

# 2. Create the sticker folder and drop your PNGs in there
mkdir -p ~/Pictures/stickers/noback
# copy your stickers (transparent PNGs) into ~/Pictures/stickers/noback/

# 3. Add to Hyprland autostart
echo 'exec-once = ~/.local/bin/desktop-stickers' >> ~/.config/hypr/autostart.conf
```

Then either restart Hyprland or run it manually:
```bash
setsid -f ~/.local/bin/desktop-stickers
```

## Configuration

Edit the constants at the top of the script:

```python
STICKER_DIR   = "~/Pictures/stickers/noback"  # where your PNGs live
WAYBAR_HEIGHT = 26                             # stickers always placed below this
EDGE_MARGIN   = 16                             # min distance from screen edges (px)
SIZE_CHOICES  = [180, 260, 340, 430]           # possible sizes (longest side, px)
MAX_TILT_DEG  = 30                             # max random tilt in either direction
MAX_WORKSPACES = 9                             # workspaces 1..N
```

## Sticker format

Plain PNGs with transparency. The file name doesn't matter. Anything in `STICKER_DIR` ending in `.png` or `.PNG` gets picked up automatically.

## Reshuffle without rebooting

```bash
pkill -f desktop-stickers && setsid -f ~/.local/bin/desktop-stickers
```
