# Wuthering Waves GRUB2 Theme

A Wuthering Waves-themed GRUB2 bootloader theme pack with 9 character variants and support for `1080p`, `2k`, and `4k` displays.

## Available Variants

| Option | Values | Default |
| :--- | :--- | :--- |
| **Themes** | `changli`, `jinhsi`, `jiyan`, `yinlin`, `encore`, `verina`, `calcharo`, `jianxin`, `shorekeeper` | `changli` |
| **Resolutions** | `1080p` (`1920x1080`), `2k` (`2560x1440`), `4k` (`3840x2160`) | `1080p` |

## Requirements

- Linux with GRUB2
- Root privileges (`sudo`)
- `dialog` *(optional — required only for the interactive menu)*
- `imagemagick` *(optional — required only when using a custom `background.jpg`)*

## Quick Start

### One-line Install (no clone required)

- **Interactive mode** (requires `dialog`):

```sh
curl -fsSL https://raw.githubusercontent.com/ngcsontrh/wuwa-grub2-theme/main/install.sh | sudo bash
```

- **Direct CLI mode**:

```sh
curl -fsSL https://raw.githubusercontent.com/ngcsontrh/wuwa-grub2-theme/main/install.sh | sudo bash -s -- -t <theme> -s <resolution>
```

### Manual Clone

1. Clone the repository:

```sh
git clone https://github.com/ngcsontrh/wuwa-grub2-theme.git
cd wuwa-grub2-theme
```

2. Run the installer:
   - **Interactive mode** (requires `dialog`):

   ```sh
   sudo ./install.sh
   ```

   - **Direct CLI mode**:

   ```sh
   sudo ./install.sh -t <theme> -s <resolution>
   ```

3. Reboot to see the new GRUB menu.

## CLI Options

Usage: `sudo ./install.sh [OPTIONS...]`

| Flag | Description |
| :--- | :--- |
| `-t, --theme <name>` | Select a theme variant (default: `changli`) |
| `-s, --screen <res>` | Select display resolution: `1080p`, `2k`, or `4k` (default: `1080p`) |
| `-b, --boot` | Install theme into `/boot/grub/themes` or `/boot/grub2/themes` instead of `/usr/share/grub/themes` |
| `-r, --remove <name>` | Uninstall the specified theme variant |
| `-h, --help` | Show help message |

## Usage Examples

- Install the **Yinlin** theme for a `2k` display:

```sh
sudo ./install.sh -t yinlin -s 2k
```

- Install the **Jinhsi** theme into `/boot/grub/themes` (or `/boot/grub2/themes`):

```sh
sudo ./install.sh -b -t jinhsi
```

- Install the **Shorekeeper** theme at `1080p`:

```sh
sudo ./install.sh -t shorekeeper -s 1080p
```

- Uninstall the **Yinlin** theme:

```sh
sudo ./install.sh -r yinlin
```

## Using a Custom Background

1. Make sure `imagemagick` (providing `convert`) is installed.
2. Prepare an image matching your target resolution:
   - `1920x1080` → `1080p`
   - `2560x1440` → `2k`
   - `3840x2160` → `4k`
3. Place the image in the repository root and name it `background.jpg`.
4. Run the installer normally:

```sh
sudo ./install.sh -t <theme> -s <resolution>
```

## Troubleshooting

### Display Resolution Looks Wrong

1. At the GRUB screen, press `c` to open the command line.
2. Run `vbeinfo` or `videoinfo` to list supported resolutions.
3. Edit `/etc/default/grub` and update:

```sh
GRUB_GFXMODE=<width>x<height>x32
```

4. Regenerate your GRUB config (e.g. `sudo grub-mkconfig -o /boot/grub/grub.cfg`, or the path used by your distro such as `/boot/grub2/grub.cfg` on Fedora).

### Restoring Your Previous GRUB Config

The installer automatically backs up `/etc/default/grub` to `/etc/default/grub.bak` before making changes (if a backup does not already exist). To restore it:

```sh
sudo cp /etc/default/grub.bak /etc/default/grub
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

*(On Kali Linux, `/etc/default/grub.d/kali-themes.cfg` is also backed up to `kali-themes.cfg.bak`.)*

## Contributing

- If you modify or add icons, remove the existing rendered icon (if any) and run:

```sh
cd assets
./render-all.sh
```

- Open a pull request from your branch or fork.
- Report bugs or requests on the [issues](issues) page.

## References

- [Grub2 theme reference](https://wiki.rosalab.ru/en/index.php/Grub2_theme_/_reference)
- [Grub2 theme tutorial](https://wiki.rosalab.ru/en/index.php/Grub2_theme_tutorial)

## Credits & License

Based on [Wuthering-grub2-themes](https://github.com/vinceliuice/Wuthering-grub2-themes) by [vinceliuice](https://github.com/vinceliuice), licensed under [GPL-3.0](LICENSE).
Modified and maintained by [ngcsontrh](https://github.com/ngcsontrh).
