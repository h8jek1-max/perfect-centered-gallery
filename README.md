# perfect-centered-gallery

🚀 **[View Live Demo / Živá ukázka zde](https://h8jek1-max.github.io/perfect-centered-gallery/)**


Perfect centered flexible grid layout for images and divs in vanilla JavaScript
# Perfect Centered Flexible Justified Gallery (Vanilla JS)

A high-performance, responsive layout engine written in pure Vanilla JavaScript that dynamically arranges images and colored DIVs into perfectly balanced rows. It fills the viewport dynamically, distributing extra space into symmetrical horizontal and vertical gaps according to harmonic proportions.

## 👥 Authors & Background
* **Original Concept & Logic:** Created by the repository owner (GitHub user), who designed the initial layout requirements and provided the foundational prototype from a canvas-based photobook engine.
* **Refactoring & Optimization:** Rewritten and mathematically optimized into an efficient DOM-based engine by an AI Collaborator, implementing advanced dynamic gap distribution, `ResizeObserver` fixes, and fade-in animations.

## ✨ Features
* **Perfect Symmetrical Centering:** Automatically centers incomplete rows both horizontally and vertically, avoiding awkward clustering on the left or in the center.
* **Harmonic Spacing (Golden Ratio Approach):** If a row has too few elements, the spacing expands naturally but stops at a calibrated maximum to keep the layout cohesive.
* **100% Native Dimension Detection:** Automatically detects image aspect ratios on-the-fly via `naturalWidth`/`naturalHeight`, removing the need to hardcode sizes.
* **Zero Jitter Loading Screen:** Features an elegant preloader that fades away seamlessly, revealing the calculated grid through an eye-pleasing staggered fade-in effect.
* **Robust Resize Handling:** Built using `ResizeObserver` to instantly recalculate positions when toggling fullscreen or closing the browser developer console (`F12`).
* **Pure Vanilla JS:** Zero external libraries (no jQuery, no React). Just high-speed native JavaScript.

## 🚀 Configuration
You can easily adjust the behavior at the top of the script:
```javascript
const NASTAVENI = {
    optimalniVyskaRadku: 220, // Ideal row height on desktop (px)
    minSirkaPrvku: 150,       // Absolute minimum element width (px)
    maxSirkaPrvku: 400,       // Maximum width limit for isolated row elements (px)
    minVyskaPrvku: 120,       // Minimum allowed element height (px)
    gap: 15,                  // Base spacing between elements (px)
    maxHarmonickyGapX: 45     // Golden Ratio limit for horizontal separation (px)
};
```

## 📄 License
This project is open-source and free to use.
