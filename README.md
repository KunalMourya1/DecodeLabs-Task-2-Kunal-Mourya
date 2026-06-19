# 📱 DecodeLabs — Project 2: Responsive Web Layout

> Industrial Training Kit · Batch 2026 · Powered by DecodeLabs

A fully responsive webpage built with pure HTML, CSS, and JavaScript — demonstrating mobile-first design, CSS Grid + Flexbox, fluid typography, and accessible navigation patterns.

---

## 🎯 Project Goal

Build a responsive webpage that works seamlessly across different screen sizes — from a 320px mobile phone to a 4K desktop monitor — using **CSS Media Queries**, without relying on any external framework.

---

## ✨ Features

- ✅ **Mobile-first CSS** — base styles target the smallest screen, then scale up
- ✅ **CSS Media Queries** at `480px`, `768px`, and `1024px` breakpoints
- ✅ **CSS Grid** for macro page layout (header, sidebar, content, footer)
- ✅ **Flexbox** for component-level alignment (nav, cards, buttons)
- ✅ **Fluid Typography** using `clamp()` — no jarring font-size jumps
- ✅ **Hamburger Navigation** — slide-in mobile menu with overlay, zero layout shift
- ✅ **Accessible Touch Targets** — all interactive elements ≥ 44×44px (WCAG)
- ✅ **No restricted zoom** — supports up to 500% magnification
- ✅ **Active nav highlighting** via `IntersectionObserver`
- ✅ **Interactive checklist** with a "badge unlock" reward on completion
- ✅ **Reduced motion support** — respects `prefers-reduced-motion`
- ✅ **Keyboard accessible** — visible focus states, `Escape` to close menu

---

## 📁 Folder Structure

```
DecodeLabs-Project2/
├── index.html      → Page structure & content
├── style.css        → All styling, design tokens, media queries
├── script.js         → Hamburger menu, tabs, checklist, scroll logic
└── README.md         → You are here
```

> ⚠️ All three files **must stay in the same folder** — they're linked by relative path (`href="style.css"`, `src="script.js"`).

---

## 🚀 How to Run

### Option 1 — VS Code + Live Server (recommended)
1. Open the project folder in VS Code (`File → Open Folder`)
2. Install the **Live Server** extension (by Ritwick Dey) from the Extensions tab
3. Right-click `index.html` → **Open with Live Server**
4. Your default browser opens with the page running live

### Option 2 — Direct Browser Open
1. Double-click `index.html`
2. It opens directly in your default browser (no live-reload, but works fine)

---

## 📱 Testing Responsiveness

1. Open the page in Chrome/Edge
2. Press `F12` to open DevTools
3. Click the **Toggle Device Toolbar** icon (or `Ctrl+Shift+M`)
4. Switch between device presets: iPhone SE, iPad, Desktop, etc.
5. Watch the layout, nav, and typography adapt at each breakpoint

---

## 🧩 Key Concepts Demonstrated

| Concept | Where to Find It |
|---|---|
| Viewport meta tag | `index.html` → `<head>` |
| Mobile-first base styles | `style.css` → top of file, before any `@media` |
| Tablet breakpoint (768px) | `style.css` → `@media (min-width: 768px)` |
| Desktop breakpoint (1024px) | `style.css` → `@media (min-width: 1024px)` |
| CSS Grid (macro layout) | `.concepts-grid`, `.checklist-grid`, `.arch-body` |
| Flexbox (micro layout) | `.navbar`, `.hero-actions`, `.strategy-card` |
| Fluid typography | `style.css` → `--fs-*` custom properties using `clamp()` |
| Hamburger menu logic | `script.js` → `openMenu()` / `closeMenu()` |
| Accessible touch targets | `style.css` → `button, a { min-height: 44px; min-width: 44px; }` |

---

## 🛠️ Tech Stack

- **HTML5** — semantic markup
- **CSS3** — custom properties, Grid, Flexbox, `clamp()`, media queries
- **Vanilla JavaScript (ES6)** — no frameworks, no dependencies
- **Google Fonts** — Space Grotesk (display) + JetBrains Mono (code/labels)

---

## ✅ Qualification Checklist

This project satisfies the DecodeLabs badge requirements:

- [x] Use CSS media queries
- [x] Responsive navigation (hamburger on mobile)
- [x] Proper spacing and alignment across all breakpoints
- [x] Verified for quality across mobile, tablet, and desktop

---

## 📚 Resources Referenced

- [MDN Web Docs](https://developer.mozilla.org/) — CSS & HTML reference
- [CSS-Tricks](https://css-tricks.com/) — layout guides
- [CanIUse.com](https://caniuse.com/) — browser support checker

---

## 📞 Contact — DecodeLabs

| | |
|---|---|
| 📞 Phone | +91 89330 06408 |
| ✉️ Email | decodelabs.tech@gmail.com |
| 🌎 Website | www.decodelabs.tech |
| 📍 Location | Greater Lucknow, India |

---

*"Coding for the device that hasn't been invented yet."*
