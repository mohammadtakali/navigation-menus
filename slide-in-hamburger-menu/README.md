# 🍔 Slide-in Hamburger Menu

🔗 **[Live Demo](https://mohammadtakali.github.io/navigation-menus/slide-in-hamburger-menu/)** · Part of [Navigation Menus](https://github.com/mohammadtakali/navigation-menus)

A hamburger button in the top-right corner that opens a frosted side panel with gradient-accent links, over a dark background with blurred colour orbs.

## ✨ How it works

- 🔘 Clicking the button runs a small JavaScript function that toggles a `data-status` attribute between `off` and `on`.
- ❌ In the open state the three lines rotate and fade into an X (`rotate(±44deg)` and `scaleX(0)` on the middle line).
- 📜 The side panel slides in from the right with `transform: translateX(100%)` to `0` and a smooth `cubic-bezier` easing.
- 🌫️ The panel uses `backdrop-filter` blur, a gradient surface and a deep shadow.
- 🎨 Accent colours live in CSS variables (`--accent-1`, `--accent-2`, `--accent-3`).
- 💡 Each link grows a gradient bar on the left and shifts its padding on hover.
- 🔎 The `:has()` selector lights up the gradient edge line when the button or panel is hovered.

## 🛠️ Stack

HTML5 · CSS3 · JavaScript

## 🚀 Run

Open `index.html` in a browser.
