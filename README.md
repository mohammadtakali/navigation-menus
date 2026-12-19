# 🧭 Navigation Menus | Modern UI Collection

A small collection of modern **navigation menu designs** — glassmorphism navbars and a slide-in hamburger menu — built with plain **HTML**, **CSS** and a few lines of **JavaScript**.

No frameworks. No build step. Every demo is a single self-contained `index.html`. ✨

---

## 📑 Table of Contents

- [🧩 Projects](#-projects)
- [🔗 Live Demos](#-live-demos)
- [📂 Repository Structure](#-repository-structure)
- [🚀 Getting Started](#-getting-started)
- [🌐 Deployment](#-deployment)
- [👤 Author](#-author)
- [📄 License](#-license)

---

## 🧩 Projects

| # | Project | What it does | Key techniques |
|---|---------|--------------|----------------|
| 1️⃣ | **[Glass Navbar + Profile Card](./glass-navbar-profile-card)** 🪟 | A glassmorphism navbar with an active-link highlight, plus a profile footer card with avatar, bio and animated social icons. | `backdrop-filter`, rotating `conic-gradient`, `@keyframes`, SVG icons, `prefers-reduced-motion` |
| 2️⃣ | **[Glass Navbar](./glass-navbar)** 💎 | A frosted-glass pill navbar with an animated gradient underline. Click a link to mark it as active. | `backdrop-filter`, animated gradient, media queries, small JS click handler |
| 3️⃣ | **[Slide-in Hamburger Menu](./slide-in-hamburger-menu)** 🍔 | A hamburger button that morphs into an X and opens a blurred side panel with gradient-accent links. | CSS variables, `:has()`, `transform` transitions, JS toggle |

---

## 🔗 Live Demos

Every project runs live on **GitHub Pages**:

| Project | Live Demo |
|---------|-----------|
| 🪟 Glass Navbar + Profile Card | [Open demo](https://mohammadtakali.github.io/navigation-menus/glass-navbar-profile-card/) |
| 💎 Glass Navbar | [Open demo](https://mohammadtakali.github.io/navigation-menus/glass-navbar/) |
| 🍔 Slide-in Hamburger Menu | [Open demo](https://mohammadtakali.github.io/navigation-menus/slide-in-hamburger-menu/) |

> 💡 Best viewed in an up-to-date browser. The hamburger menu uses `:has()` (Chrome/Edge 105+, Safari 15.4+, Firefox 121+).

---

## 📂 Repository Structure

```text
navigation-menus/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── glass-navbar/
│   └── index.html
│
├── glass-navbar-profile-card/
│   ├── index.html
│   └── images/
│       └── photo_2026-09-04_15-04-50.jpg
│
└── slide-in-hamburger-menu/
    └── index.html
```

Each project is fully self-contained: styles and scripts live inside its own `index.html`, so you can copy any folder out and it will keep working.

---

## 🚀 Getting Started

No tools required.

**1. Clone the repository**

```bash
git clone https://github.com/mohammadtakali/navigation-menus.git
cd navigation-menus
```

**2. Open a project**

Open the `index.html` inside any project folder, or serve the whole repo locally:

```bash
npx serve .
# or
python3 -m http.server
```

---

## 🌐 Deployment

Deploy for free with **GitHub Pages**:

1. Push the project to GitHub.
2. Open **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Select the `main` branch and the `/ (root)` folder, then click **Save**.
5. After a couple of minutes each demo is live at `https://mohammadtakali.github.io/navigation-menus/<project-folder>/` 🎉

---

## 👤 Author

**Mohammad Takali** — Front-end Developer

- 🐙 [GitHub](https://github.com/mohammadtakali)
- 💼 [LinkedIn](https://www.linkedin.com/in/mohammad-takali-b9b820434)
- 📸 [Instagram](https://instagram.com/mohammadtakali.dev)

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

<p align="center">Made with ❤️, HTML & CSS</p>
