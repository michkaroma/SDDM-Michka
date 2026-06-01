# SDDM-Michka

A custom SDDM login theme based on [sddm-eucalyptus-drop](https://gitlab.com/Matt.Jolly/sddm-eucalyptus-drop) by Matt Jolly, modified by Michka.

## Dependencies

- `sddm`
- `qt5-quickcontrols2`
- `qt5-graphicaleffects`

```bash
sudo pacman -S sddm qt5-quickcontrols2 qt5-graphicaleffects
```

## Installation

**1. Clone the repository**
```bash
git clone https://github.com/michkaroma/SDDM-Michka.git
```

**2. Copy the theme to the SDDM themes directory**
```bash
sudo cp -r SDDM-Michka /usr/share/sddm/themes/
```

**3. Set the theme in SDDM configuration**

Create or edit `/etc/sddm.conf.d/theme.conf`:
```ini
[Theme]
Current=SDDM-Michka
```

**4. Test the theme (optional)**
```bash
sddm-greeter --test-mode --theme /usr/share/sddm/themes/SDDM-Michka
```

**5. Restart SDDM**
```bash
sudo systemctl restart sddm
```

## Customisation

Edit `theme.conf` to change the background, colors, font, clock format, and more. All options are documented inside the file.

## Credits

Based on [sddm-eucalyptus-drop](https://gitlab.com/Matt.Jolly/sddm-eucalyptus-drop) — © 2022 Matt Jolly, GPL-3.0-or-later.
