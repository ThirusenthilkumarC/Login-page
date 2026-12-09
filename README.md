
<div align="center">

<!-- Animated Typing Header -->
<img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=700&size=28&pause=1000&color=A855F7&center=true&vCenter=true&width=650&lines=NOVA+—+Futuristic+Login+Experience;A+New+Dimension+of+Authentication+UI;Glassmorphism+%E2%80%A2+Neon+Glow+%E2%80%A2+Smooth+Motion" alt="NOVA Typing Animation" />

*Where futuristic design meets clean, lightweight frontend architecture.*

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Responsive](https://img.shields.io/badge/Responsive-100%25-A855F7?style=for-the-badge)](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Responsive_Design)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-22D3EE?style=for-the-badge)](#)

[✨ Key Features](#-key-features) • [🎞️ Animations & Motion](#-animations--motion-system) • [🎨 Design System](#-design-system) • [🚀 Quick Start](#-quick-start) • [🔐 Security Notes](#-security-notes)

</div>

---

## 🌠 Overview

**NOVA** is a responsive, single-file authentication interface built with **HTML5, CSS3, and Vanilla JavaScript**. Designed around dark-mode glassmorphism and cyberpunk-inspired neon accents, it transforms a standard login screen into an interactive, tactile experience—with **zero external frameworks or libraries**.

---

## 🎞️ Animations & Motion System

NOVA combines **HTML5 `<canvas>` rendering** with hardware-accelerated **CSS3 keyframes and transitions** to keep frame rates smooth across desktop and mobile devices:

* **🌌 Interactive Particle Field (HTML Canvas):** Lightweight, continuously drifting ambient particles rendered on `<canvas>` with subtle opacity pulsing and viewport resize recalculation.
* **🪟 Staggered Card Entrance:** Smooth `translateY` and `opacity` fade-in sequence upon page load so the glass card and form elements settle cleanly into view.
* **⚡ Neon Focus & Glow Transitions:** Input fields smoothly transition border colors (`#A855F7` / `#22D3EE`) and outer `box-shadow` glow rings when focused.
* **🚀 Button Hover & Micro-Interactions:** Primary CTA and social OAuth buttons feature gradient shift animations, subtle upward elevation (`transform: translateY(-2px)`), and active click feedback.
* **🔔 Slide-In Toast Notifications:** Custom JavaScript-driven notification banners animate into view for validation errors, demo login states, and secondary actions.
* **♿ Reduced-Motion Support:** Respects `@media (prefers-reduced-motion: reduce)` by disabling non-essential particle loops and entrance transitions for motion-sensitive users.

---

## ✨ Key Features

### 🔐 Authentication & Form UX
* **Real-Time Input Validation:** Checks email syntax via regex and enforces a minimum 6-character password rule before submission, displaying clear inline/toast feedback.
* **Show / Hide Password Toggle:** One-click visibility switcher that dynamically toggles input `type` between `password` and `text` with updated icon states.
* **Remember Me & Recovery Controls:** Styled custom checkbox state, *Forgot Password* trigger, and *Create Account* flow hooks.
* **Social Sign-In UI:** Ready-to-wire **Google** and **GitHub** authentication buttons with branded vector icons and interactive feedback.

### 🎨 Visual & Responsive Architecture
* **Frosted Glassmorphism Card:** Layered `backdrop-filter: blur()` surface over a deep-space (`#080914`) geometric grid and ambient radial lighting.
* **Single-File Portability:** Complete HTML structure, CSS variables/animations, and JavaScript logic encapsulated cleanly inside `index.html` for instant deployment.
* **Fluid Multi-Device Layout:** Adapts seamlessly across widescreen desktops, laptops, tablets, and mobile screens with touch-friendly tap targets.
* **Semantic & Accessible:** Uses proper `<label>` associations, ARIA live regions for notifications, and full keyboard tab navigation.

---

## 🎨 Design System

| Token | Hex / Value | Role |
| :--- | :--- | :--- |
| **Deep Space** | `#080914` | Primary canvas background |
| **Glass Surface** | `rgba(255, 255, 255, 0.05)` | Translucent card fill with `backdrop-filter` |
| **Neon Purple** | `#A855F7` | Primary brand accent & focus glow |
| **Electric Cyan** | `#22D3EE` | Secondary highlight & gradient stop |
| **Neon Pink** | `#EC4899` | Ambient background aura & hover accent |
| **Primary Text** | `#F5F5FF` | High-contrast headings and inputs |
| **Muted Gray** | `#A4A7C4` | Labels, placeholders, and helper text |

---

## 📂 Project Structure

```text
Login-page/
├── index.html      # Complete single-file app (HTML5 + CSS3 + Vanilla JS)
└── README.md       # Project documentation
