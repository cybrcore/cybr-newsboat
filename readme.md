<img src="https://raw.githubusercontent.com/cybrcore/cybrcore/refs/heads/main/assets/repo-banners/cybr-newsboat-banner-top.png"/>

# Showcase
<img src="https://raw.githubusercontent.com/cybrcore/cybrcore/refs/heads/main/assets/showcase/cybr-newsboat.png"/>
<p align="center">
  <em>newsboat ↗ (feed)</em>
</p>
<img src="https://raw.githubusercontent.com/cybrcore/cybrcore/refs/heads/main/assets/showcase/cybr-newsboat3.png"/>
<p align="center">
  <em>newsboat ↗ (article)</em>
</p>

# Steps
## 0. Before you start
- Make sure [Geist Mono Nerd Font](https://www.nerdfonts.com/font-downloads) is installed, you can do that from terminal with:
```bash
curl -L https://github.com/ryanoasis/nerd-fonts/releases/latest/download/GeistMono.zip -o GeistMono.zip
mkdir -p ~/.local/share/fonts
unzip GeistMono.zip -d ~/.local/share/fonts/GeistMono
fc-cache -fv
```
- Make sure newsboat is installed: `sudo pacman -S newsboat`
- See [Installation Guide](https://github.com/cybrcore/cybrdots/blob/main/INSTALL.md) if you're coming from [cybr-hyprland](https://github.com/cybrcore/cybr-hyprland) and haven't set up prerequisites yet
- [newsboat Github](https://github.com/newsboat/newsboat) | [Arch wiki](https://wiki.archlinux.org/title/Newsboat)

## 1. Create config file

```sh
$EDITOR ~/.newsboat/config
```

## 2. Insert [config.newsboat](../newsboat/config) inside the config file

## 3. Create url file

```sh
$EDITOR ~/.newsboat/urls

# Paste this section inside:
"~./newsboat/feed"
"​├─  /tag"
https://url.com/feed "​├─  /tag"

"​├─  /tag/nested"
https://url.com/feed "‌│  ├──  /tag/nested"
```

## 4. How it works
Feed view:
- `"~./newsboat/feed"` - Decorative element, optional
- `"​├─  /tag"` - Essentialy an empty feed, serves as a separator of tagged feeds

Tag view:
- `https://url.com/feed "​├─  /tag"` - Tag contains tree elements so that in tag view (T key), the tree structure is achieved
- `"​├─  /tag/nested"` - Tags like "/tag/nested" are NOT real nesting - just visual workaround
- Tree characters inside tags are purely cosmetic and don't affect functionality
