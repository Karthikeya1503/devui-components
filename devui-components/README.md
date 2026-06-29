<div align="center">

# 🎨 DevUI Components

[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen?style=for-the-badge)](CONTRIBUTING.md)

**A free, open-source collection of beautiful copy-paste UI components.**
No framework. No install. No dependencies. Just pure HTML + CSS.

**[🌐 Live Demo](https://karthikeya1503.github.io/devui-components)** · [Components](#-components) · [Themes](#-themes) · [Contributing](#-contributing)

</div>

---

## ✨ Why DevUI Components?

| Feature | Details |
|---|---|
| 🚀 **Zero Dependencies** | Pure HTML + CSS + vanilla JS — no npm, no install |
| 📋 **Copy-Paste Ready** | Every component is self-contained — grab what you need |
| 🎨 **3 Beautiful Themes** | Dark · Glassmorphism · Neon — switch with one CSS class |
| 📱 **Fully Responsive** | Every component works on mobile, tablet and desktop |
| ♿ **Accessible** | Follows WCAG 2.1 guidelines — proper ARIA labels |
| 🌗 **Dark Mode Native** | Built dark-first. Light mode optional |
| 🔧 **CSS Variables** | Easily theme every component with CSS custom properties |
| ⚡ **Lightweight** | No bloat. Average component is under 30 lines of CSS |

---

## 📦 Components

### 🔘 Buttons
| Component | Preview | Code |
|---|---|---|
| Primary / Secondary / Ghost | ✅ | [View](components/buttons/) |
| Icon Buttons | ✅ | [View](components/buttons/) |
| Gradient Buttons | ✅ | [View](components/buttons/) |
| Glow / Neon Buttons | ✅ | [View](components/buttons/) |
| Loading Button | ✅ | [View](components/buttons/) |
| 3D Press Button | ✅ | [View](components/buttons/) |

### 🃏 Cards
| Component | Preview | Code |
|---|---|---|
| Glass Card | ✅ | [View](components/cards/) |
| Hover Tilt Card | ✅ | [View](components/cards/) |
| Profile Card | ✅ | [View](components/cards/) |
| Pricing Card | ✅ | [View](components/cards/) |
| Stats Card | ✅ | [View](components/cards/) |
| Blog Card | ✅ | [View](components/cards/) |

### 📝 Forms
| Component | Preview | Code |
|---|---|---|
| Floating Label Input | ✅ | [View](components/forms/) |
| Glassmorphism Form | ✅ | [View](components/forms/) |
| OTP Input | ✅ | [View](components/forms/) |
| Toggle Switch | ✅ | [View](components/forms/) |
| Range Slider | ✅ | [View](components/forms/) |
| Search Bar | ✅ | [View](components/forms/) |

### ⏳ Loaders
| Component | Preview | Code |
|---|---|---|
| Spinner (8 styles) | ✅ | [View](components/loaders/) |
| Skeleton Screen | ✅ | [View](components/loaders/) |
| Progress Bar | ✅ | [View](components/loaders/) |
| Dots Loader | ✅ | [View](components/loaders/) |
| Pulse Loader | ✅ | [View](components/loaders/) |

### 🧭 Navbar
| Component | Preview | Code |
|---|---|---|
| Glassmorphism Navbar | ✅ | [View](components/navbar/) |
| Sidebar Nav | ✅ | [View](components/navbar/) |
| Floating Navbar | ✅ | [View](components/navbar/) |
| Mobile Hamburger | ✅ | [View](components/navbar/) |

### 🪟 Modals
| Component | Preview | Code |
|---|---|---|
| Glass Modal | ✅ | [View](components/modals/) |
| Slide-in Drawer | ✅ | [View](components/modals/) |
| Confirmation Dialog | ✅ | [View](components/modals/) |
| Toast Notifications | ✅ | [View](components/modals/) |

### 🎬 Animations
| Component | Preview | Code |
|---|---|---|
| Text Gradient Reveal | ✅ | [View](components/animations/) |
| Scroll Fade In | ✅ | [View](components/animations/) |
| Floating Elements | ✅ | [View](components/animations/) |
| Typewriter Effect | ✅ | [View](components/animations/) |
| Particle Background | ✅ | [View](components/animations/) |
| Magnetic Button | ✅ | [View](components/animations/) |

---

## 🎨 Themes

### 🌑 Dark Theme (Default)
```html
<link rel="stylesheet" href="themes/dark.css">
```

### 🔮 Glassmorphism Theme
```html
<link rel="stylesheet" href="themes/glass.css">
```

### ⚡ Neon Theme
```html
<link rel="stylesheet" href="themes/neon.css">
```

---

## 🚀 Quick Start

### Option 1 — Direct CDN (coming soon)
```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/Karthikeya1503/devui-components/themes/dark.css">
```

### Option 2 — Download & Use
```bash
git clone https://github.com/Karthikeya1503/devui-components.git
```
Open any `components/*/index.html` file in your browser — copy what you like!

### Option 3 — Copy-Paste
Open the [Live Demo](https://karthikeya1503.github.io/devui-components), find the component you want, click **"Copy CSS"** and paste it into your project.

---

## 🗂️ Folder Structure

```
devui-components/
├── index.html                  ← Interactive showcase (open this!)
├── themes/
│   ├── dark.css                ← Dark theme variables
│   ├── glass.css               ← Glassmorphism theme
│   └── neon.css                ← Neon/cyberpunk theme
├── components/
│   ├── buttons/
│   │   ├── index.html          ← Button demos
│   │   └── buttons.css         ← Button styles
│   ├── cards/
│   │   ├── index.html
│   │   └── cards.css
│   ├── forms/
│   │   ├── index.html
│   │   └── forms.css
│   ├── loaders/
│   │   ├── index.html
│   │   └── loaders.css
│   ├── modals/
│   │   ├── index.html
│   │   └── modals.css
│   ├── navbar/
│   │   ├── index.html
│   │   └── navbar.css
│   └── animations/
│       ├── index.html
│       └── animations.css
└── CONTRIBUTING.md
```

---

## 🤝 Contributing

This project thrives on community contributions! Here's how to add your own component:

1. **Fork** this repo
2. Create a branch: `git checkout -b component/your-component-name`
3. Add your component inside the correct `components/` folder
4. Add a demo in that folder's `index.html`
5. Open a **Pull Request** with a screenshot

### What makes a good contribution?
- ✅ Pure CSS (no Tailwind, no Bootstrap)
- ✅ Responsive by default
- ✅ Works with at least one theme
- ✅ Under 50 lines of CSS ideally
- ✅ Includes a clear demo

Read the full [Contributing Guide](CONTRIBUTING.md) for details.

---

## 🗺️ Roadmap

- [x] Buttons (6 variants)
- [x] Cards (6 variants)
- [x] Forms (6 variants)
- [x] Loaders (5 variants)
- [x] Modals & Toasts
- [x] Navbar components
- [x] CSS Animations toolkit
- [x] Dark theme
- [x] Glassmorphism theme
- [x] Neon theme
- [ ] Accordion & Tabs
- [ ] Data Table component
- [ ] Chart components (pure CSS)
- [ ] Timeline component
- [ ] Pricing section templates
- [ ] Full page templates
- [ ] CDN hosting via jsDelivr
- [ ] VS Code snippet extension

---

## 📄 License

MIT License — free to use in personal and commercial projects.  
See [LICENSE](LICENSE) for full details.

---

<div align="center">

**If this saved you time, drop a ⭐ — it really helps!**

Built with ❤️ by [Jarugula Venkata Karthikeya](https://github.com/Karthikeya1503)

*HTML · CSS · JavaScript · No dependencies · Just vibes*

</div>
