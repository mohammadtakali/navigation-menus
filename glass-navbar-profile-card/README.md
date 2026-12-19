# 🪟 Glass Navbar + Profile Card

🔗 **[Live Demo](https://mohammadtakali.github.io/navigation-menus/glass-navbar-profile-card/)** · Part of [Navigation Menus](https://github.com/mohammadtakali/navigation-menus)

A glassmorphism navbar on top of a profile footer card with avatar, role, short bio and social links.

## ✨ How it works

- 🪟 The navbar uses `backdrop-filter`, a translucent surface and an animated gradient underline. Clicking a link marks it as active with a small JavaScript function.
- 🌀 The footer has a rotating `conic-gradient` behind the card, animated with `@keyframes`, which creates a glowing moving border.
- 🧑 The avatar has an animated gradient ring and a pulsing status dot.
- ✨ The name uses a shine effect: a `background-clip: text` gradient that slides across the letters.
- 🔗 Social icons are inline SVGs with per-brand hover colours and tooltips built from a `data-tip` attribute with `content: attr(data-tip)`.
- ♿ Animations are turned off for visitors who prefer reduced motion (`prefers-reduced-motion`).
- 📱 Media queries adapt the layout to small screens.

## 🛠️ Stack

HTML5 · CSS3 · JavaScript

## 📂 Files

```text
glass-navbar-profile-card/
├── index.html
└── images/
    └── photo_2026-09-04_15-04-50.jpg
```

## 🚀 Run

Open `index.html` in a browser. Keep the `images` folder next to it.
