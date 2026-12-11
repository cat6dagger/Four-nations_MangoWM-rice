# 🌊 The Four Nations | MangoWM Rice

A Four Nations-inspired Linux desktop setup built with **MangoWM** and **Waybar**.

## 🌏 Preview

![Four Nations MangoWM Desktop](screenshots/MangoWM.png)


## The Four Nations

| Nation | Colour | Hex |
|---|---|---|
| Water Tribe 🌊 | Blue | `#8DB9D6` |
| Earth Kingdom 🌱 | Green | `#A7C99B` |
| Fire Nation 🔥 | Coral | `#E77B68` |
| Air Nomads 🌪️ | Sand | `#E6A76B` |

## ✨ Features

- Transparent Waybar
- Custom Four Nations icon font
- Four-colour themed Waybar modules
- MangoWM window borders matching the theme
- Monocraft typography
- Minimal, keyboard-driven desktop

## 📁 Structure

```text
four-nations-mango-rice/
├── fonts/
│   └── FourNationsIcons.ttf
├── mango/
│   └── config.conf
├── waybar/
│   ├── config.jsonc
│   ├── style.css
│   └── icons/
└── README.md
```

## 📦 Requirements

- Arch Linux
- MangoWM
- Waybar with Mango module support
- Monocraft font
- Four Nations icon font included in this repository
- Font Awesome
- Your preferred wallpaper tool

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/cat6dagger/four-nations-mango-rice.git
cd four-nations-mango-rice
```

Install the icon font:

```bash
mkdir -p ~/.local/share/fonts
cp fonts/FourNationsIcons.ttf ~/.local/share/fonts/
fc-cache -f
```

Install Waybar configuration:

```bash
mkdir -p ~/.config/waybar
cp waybar/config.jsonc ~/.config/waybar/
cp waybar/style.css ~/.config/waybar/
cp -r waybar/icons ~/.config/waybar/
```

MangoWM configuration:

Back up your existing configuration before copying or merging `mango/config.conf` into your MangoWM configuration.

Set your own wallpaper and adjust application launch commands to match your system.

Restart Waybar and reload MangoWM.

## 🎨 Fonts

- Monocraft
- Font Awesome
- Four Nations Icons (included)

## ⚠️ Disclaimer

This is an unofficial, fan-made Avatar-inspired desktop rice. It is not affiliated with or endorsed by Nickelodeon or the creators of Avatar: The Last Airbender.

Check individual asset licences before redistributing them.

---

Made with 🌊 🌱 🔥 🌪️ and a lot of Linux tinkering.
