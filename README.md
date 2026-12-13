# Noël du Jura (Dark)

A dark [Omarchy](https://omarchy.org) theme inspired by winter nights and festive lights in the Jura mountains.

![Noël du Jura Preview](preview.png)

## Install

```bash
omarchy theme install https://github.com/fix/omarchy-noel-du-jura-theme.git
```

## Companion Icon Set (macOS Tahoe)

Pair this theme with the rounded macOS Tahoe-inspired icon pack:

```bash
omarchy icons install https://github.com/fix/omarchy-macos-tahoe-icons.git
```

Repository: [omarchy-macos-tahoe-icons](https://github.com/fix/omarchy-macos-tahoe-icons)

## Optional: macOS-like Rounded & Frosted Glass Settings

For security, `omarchy theme install` ignores `*.lua` files and does not overwrite your personal Hyprland or shell layout settings. To match the rounded macOS Sequoia / Tahoe Liquid Glass look, add the following to your local config files:

### 1. Rounded corners, gaps & soft shadows (`~/.config/hypr/looknfeel.lua`)

```lua
-- macOS Sequoia / Tahoe Liquid Glass look and feel
hl.config({
  general = {
    gaps_in = 6,
    gaps_out = 12,
    border_size = 1,
  },

  decoration = {
    rounding = 8,
    rounding_power = 3,

    shadow = {
      enabled = true,
      range = 28,
      render_power = 4,
      color = "rgba(00000055)",
      color_inactive = "rgba(00000033)",
    },
  },
})
```

### 2. Subtle frosted glass opacity (`~/.config/hypr/hyprland.lua`)

```lua
-- Override glassy's 0.75 window opacity with a subtle, readable frosted glass (94% active / 90% inactive).
o.window(".*", { opacity = "0.94 override 0.90 override" })
```

### 3. Transparent top bar & glassy bottom dock (`~/.config/omarchy/shell.json`)

```json
{
  "bar": {
    "background": "none",
    "position": "top"
  },
  "dock": {
    "background": "glassy",
    "position": "bottom",
    "visibility": "first-app"
  }
}
```

## Light Variant

Looking for the light version? See [omarchy-noel-du-jura-light-theme](https://github.com/fix/omarchy-noel-du-jura-light-theme).
