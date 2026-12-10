<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=DM+Serif+Text&weight=100&size=31&pause=1000&color=F7BE6C&center=true&width=435&lines=%F0%9F%A7%91%E2%80%8D%F0%9F%92%BBKatifetch%F0%9F%A7%91%E2%80%8D%F0%9F%92%BB" alt="Typing SVG">
</p>

<p align="center">
  <a href="https://github.com/ximimoments/katifetch"><img src="https://img.shields.io/github/stars/ximimoments/katifetch?style=for-the-badge&logo=github&label=Stars" alt="Stars"></a>
  <a href="https://github.com/ximimoments/katifetch/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ximimoments/katifetch?style=for-the-badge" alt="License"></a>
  <a href="https://github.com/ximimoments/katifetch/issues"><img src="https://img.shields.io/github/issues/ximimoments/katifetch?style=for-the-badge&logo=bug&label=Issues" alt="Issues"></a>
</p>

<p align="center">
  <a href="https://repology.org/project/katifetch/versions"><img src="https://repology.org/badge/vertical-allrepos/katifetch.svg" alt="Packaging status"></a>
</p>

COPR: 13.1

> **Version 13.1** — official release

**Katifetch** is a system info tool written in Bash, forked from Neofetch. ASCII logos, themes, and config via `~/.katifetchrc`.

[Screenshot](https://raw.githubusercontent.com/ximimoments/katifetch/main/screenshots/katifetch.png)

## 💡 What is Katifetch for?

For showing your system at a glance — and showing it off.

One command, and you see your hardware, your software, and your setup, next to your distro logo, an image, or any custom ASCII art you want.

It was born as a fork of Neofetch. Neofetch was discontinued, so Katifetch keeps that idea alive — and pushes it further.

> In short: Neofetch showed your system. Katifetch shows *your* system, your way.

- **Everyday use:** check CPU, GPU, RAM, disk, uptime, shell, DE / WM in seconds
- **Ricing / sharing setups:** themes, colors, logos, Nerd Fonts, images, custom ASCII
- **Screenshots and community:** a clean way to show *“this is my system”*
- **Scripts and bars:** one value at a time, or JSON output

## 🚀 Quick install

```bash
git clone https://github.com/ximimoments/katifetch.git
cd katifetch
chmod +x install.sh
./install.sh
```

```bash
katifetch
```

## 📖 Command guide — what each command is for

| Command | What it's for |
|---|---|
| `katifetch` | Show everything: hardware + software + logo + palette |
| `katifetch memory` | Show only one thing, e.g. Memory — for bars / scripts |
| `katifetch memory uptime wm` | Show only a few things, one per line |
| `katifetch --disable cpu gpu` | Hide lines you don't want to show |
| `katifetch --ascii` | Use ASCII logo backend |
| `katifetch --ascii_distro arch` | Show another distro's ASCII logo, even if it's not yours |
| `katifetch -L` / `katifetch --logo` | Show only the ASCII logo, hide the info |
| `katifetch --source ~/wallpaper.png` | Show your system next to an image / wallpaper |
| `katifetch --kitty ~/wallpaper.png` | Same, but with the kitty image backend |
| `katifetch --backend kitty` | Change how the image is displayed (kitty, sixel, w3m, chafa, jp2a, caca, catimg, viu, etc.) |
| `katifetch --source wallpaper` | Use your wallpaper as the image automatically |
| `katifetch --off` | No ASCII / image, only info |
| `katifetch --json` | Same info, but machine-readable — for scripts and bars |
| `katifetch --config ~/.katifetchrc` | Use your own config: themes, colors, what to show |
| `katifetch --help` | See all options |
| `katifetch --version` | See your version (13.1) |

### Examples

```bash
# Just show my system
katifetch

# Only what I need, for a bar / script
katifetch memory
katifetch memory uptime wm

# My system, with my wallpaper, no CPU / GPU lines
katifetch --source ~/wallpaper.png --disable cpu gpu

# A different logo, for fun / screenshots
katifetch --ascii_distro arch

# Only the logo
katifetch --logo
```

---

<p align="center"><small>Free and open-source — Built with ❤️ in Uruguay 🇺🇾</small></p>

> *Katifetch is an independent project, not affiliated with Fedora, Red Hat, Valve, or any BSD project. Trademarks and logos belong to their respective owners and are used for identification only.*
