# ✨ Interactive Glowing Product Card 🌟

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge" alt="License: MIT" />
  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen.svg?style=for-the-badge" alt="PRs Welcome" />
</p>

<p align="center">
  A sleek, modern, and interactive <b>3D Glowing Product Showcase Card</b> crafted with pure <b>HTML5</b> and <b>CSS3</b>. Features seamless morphing transitions, 3D scale & rotation effects, and vibrant neon glow drop-shadow filters.
</p>

---

## 🎯 Table of Contents
- [✨ Key Features](#-key-features)
- [🎬 Animation Breakdown](#-animation-breakdown)
- [📂 Project Structure](#-project-structure)
- [🚀 Quick Start](#-quick-start)
- [🎨 Customization Guide](#-customization-guide)
- [📱 Responsiveness](#-responsiveness)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [👤 Author](#-author)

---

## ✨ Key Features

- ⚡ **Pure CSS3 Magic:** Zero JavaScript required — all layout transforms, timing choreography, and hover states run natively in CSS.
- 🔮 **Morphing Emblem:** The circular emblem with a neon glow smoothly expands into a rounded product card background on hover.
- 🥤 **3D Floating Product:** The product bottle emerges dynamically with 3D scaling and angular rotation (`rotate(15deg)`), popping out of the card bounds.
- 💫 **Glowing Neon Drop-Shadow:** Multi-layered CSS `drop-shadow` filters produce an intense, realistic neon lighting effect.
- ⏱️ **Choreographed Animation Delays:** Staggered transitions ensure elements appear in a natural sequence on enter and exit cleanly without awkward overlaps.
- 📱 **Responsive & Accessible:** Fully mobile-friendly layout with support for keyboard navigation (`:focus-within` and `tabindex="0"`).

---

## 🎬 Animation Breakdown

| State | Visual Behavior |
| :--- | :--- |
| **💤 Resting State** | Compact 300×350px card featuring a glowing circular badge with the brand logo centered. Product details and bottle remain hidden. |
| **Hover / Focus** | Card smoothly widens to 600px. The central logo fades out, the glowing circle expands to fill the card background, the bottle floats in from 3D space, and the product info slides in from the left. |
| **👋 Unhover** | The product bottle and text retreat cleanly first, allowing the card to collapse back into its resting emblem without lag. |

---

## 📂 Project Structure

```bash
📦 Glowing-Product-Card
 ┣ 📜 index.html    # Semantic HTML5 markup with accessible attributes
 ┣ 🎨 style.css      # CSS3 styles, variables, transitions & responsive queries
 ┣ 🖼️ logo.png       # Brand emblem/logo
 ┣ 🍾 bottle.png     # Product visual asset
 ┣ 📄 README.md      # Documentation
 ┗ 🔒 .gitignore     # Ignored files (.DS_Store, temporary files)
```

---

## 🚀 Quick Start

No build tools, bundlers, or package managers needed!

1. **Clone the repository:**
   ```bash
   git clone https://github.com/pabitralenka07/Product-card.git
   ```

2. **Navigate to the project folder:**
   ```bash
   cd Product-card
   ```

3. **Launch the project:**
   - Double-click `index.html` to open it in your favorite browser.
   - Or run with a local server (e.g., Live Server in VS Code):
     ```bash
     npx serve .
     ```

---

## 🎨 Customization Guide

Easily adapt this card for any brand or product by tweaking a few variables in `style.css`:

### 1. Change the Theme Glow Color
Update the CSS custom property `:root` inside `style.css`:
```css
:root {
  --clr: #203485;             /* Primary neon glow & card hover background */
  --accent-btn: #d52b1e;      /* CTA button background */
  --accent-btn-hover: #ba2115;/* CTA button hover state */
}
```

### 2. Replace Product Assets
Simply replace `logo.png` and `bottle.png` with your own transparent PNG images:
- **`logo.png`:** Square or circular brand logo (recommended: ~500×500px).
- **`bottle.png`:** Transparent cutout of your product (can, bottle, shoe, sneaker, etc.).

---

## 📱 Responsiveness

The card is optimized for screens of all sizes:
- **Desktop (> 640px):** Expands horizontally from 300px to 600px for a two-column showcase.
- **Mobile (≤ 640px):** Adjusts width dynamically up to 90vw, maintaining aesthetic proportions without overflowing the screen.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the Project 🍴
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'feat: Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request 🚀

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

## 👤 Author

**Pabitra Lenka**

- 🐙 GitHub: [@pabitralenka07](https://github.com/pabitralenka07)
- 💼 LinkedIn: [Pabitra Lenka](https://www.linkedin.com/in/pabitralenka)

---

<p align="center">
  ⭐ <b>Enjoyed this project? Give it a star on GitHub!</b> ⭐
</p>
