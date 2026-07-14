# Xhentry — Immersive UI/Design Showcase

Xhentry is a high-end, cinematic web experience built to feel like a premium product launch site and a modern UI showcase in one. It blends bold typography, layered video, custom motion, and polished interaction design to create a website that feels more like an interactive digital experience than a traditional landing page.

This project was designed to push the boundaries of visual storytelling on the web and to demonstrate what is possible when motion, composition, and product design come together with precision.

![Hero Section] https://collection.cloudinary.com/dsocfmbdp/a950956bc39a2df92642e9a79ac21070
![Features Section]https://collection.cloudinary.com/dsocfmbdp/1ca31d4fb12661eb38249e8687e8721e

---

## Overview

This application is a modern single-page experience crafted with React, Vite, Tailwind CSS, and **GSAP**. It is intentionally styled to feel sleek, futuristic, and immersive — the kind of experience you might expect from a world-class product brand, creative studio, or interactive agency.

Every section is built to feel intentional and premium:

- A cinematic hero section with layered video and animated transitions
- Scroll-driven reveal animations and motion storytelling
- Rich hover states, tile effects, and custom clip-path composition
- Custom typography and a highly polished, editorial visual language
- A strong emphasis on atmosphere, depth, and interaction

---

## Why this project exists

This site is not just a portfolio page or a simple marketing demo. It is a deliberate showcase of modern UI/design execution at a high level.

It was built to highlight:

- Strong visual hierarchy and immersive layout composition
- Motion design that feels fluid and purposeful
- Experimental but refined interaction patterns
- A premium look and feel that feels polished from top to bottom
- The ability to turn a product concept into a memorable digital experience

In other words, this project is meant to present UI and design skill in the most expressive and impressive way possible.

---

## Tech Stack

### Core
- React 18
- Vite 5
- JavaScript (ESM)

### Styling
- Tailwind CSS
- Custom utility classes and design systems embedded in the app
- Custom fonts and layered visual effects

### Animation & Interaction (The Heart of This Project)
- **GSAP (GreenSock Animation Platform)** - The core animation engine powering the entire experience
- **@gsap/react** - React integration for GSAP hooks and context management
- **ScrollTrigger** - Scroll-based animation orchestration for storytelling
- Interactive hover and tilt effects with real-time mouse tracking
- Custom transform, clip-path, and masking techniques
- Complex animation timelines with staggered sequencing

### Supporting Libraries
- react-icons
- react-use
- clsx

---

## GSAP-Powered Animation System

This project is fundamentally built around GSAP, which serves as the animation engine for virtually every interactive and visual element on the site. The animation system is designed to be performant, smooth, and visually striking.

### How GSAP is Used Throughout the Site

#### Hero Section - Video Morphing & Clip-Path Animations
The hero section features complex video transitions using GSAP's timeline system:
- **Video frame morphing**: Seamless transitions between multiple video assets using scale and transform animations
- **Dynamic clip-path manipulation**: The video frame morphs from a standard rectangle to a custom polygon shape as users scroll
- **ScrollTrigger integration**: Animations are synchronized with scroll position for a cinematic feel
- **Loading state management**: GSAP coordinates video preloading with smooth loading transitions

```javascript
// Example from Hero.jsx - Video transition animation
gsap.to("#next-video", {
  transformOrigin: "center center",
  scale: 1,
  width: "100%",
  height: "100%",
  duration: 1,
  ease: "power1.inOut",
  onStart: () => nextVdRef.current.play(),
});
```

#### AnimatedTitle Component - Scroll-Triggered Text Reveals
Custom component that uses GSAP ScrollTrigger for sophisticated text animations:
- **Word-by-word staggering**: Each word animates in with precise timing control
- **3D transforms**: Text elements rotate and translate in 3D space for depth
- **Scroll synchronization**: Animations trigger based on viewport position
- **Context management**: Proper cleanup using GSAP context for performance

```javascript
// Example from AnimatedTitle.jsx - Scroll-triggered text animation
titleAnimation.to(".animated-word", {
  opacity: 1,
  transform: "translate3d(0, 0, 0) rotateY(0deg) rotateX(0deg)",
  ease: "power2.inOut",
  stagger: 0.02,
}, 0);
```

#### Features Section - Interactive Tilt & Hover Effects
The bento-grid style cards feature sophisticated mouse-tracking animations:
- **Real-time tilt calculations**: Mouse position determines 3D rotation angles
- **Perspective transforms**: CSS perspective combined with GSAP for depth
- **Radial gradient hover effects**: Dynamic cursor-following glow effects
- **Smooth transitions**: All interactions use GSAP easing for premium feel

```javascript
// Example from Features.jsx - 3D tilt effect
const tiltX = (relativeY - 0.5) * 5;
const tiltY = (relativeX - 0.5) * -5;
const newTransform = `perspective(700px) rotateX(${tiltX}deg) rotateY(${tiltY}deg) scale3d(.95, .95, .95)`;
```

### Animation Performance & Best Practices
- **Context cleanup**: All GSAP animations use proper context management to prevent memory leaks
- **ScrollTrigger optimization**: Animations are efficiently tied to scroll position
- **Hardware acceleration**: Transforms use GPU-accelerated properties for smooth performance
- **Staggered sequencing**: Complex animations are broken into staggered steps for visual rhythm

---

## Modern Animation & Asset Experience

This is an **animation-heavy, asset-heavy website** that pushes the boundaries of what's possible in modern web development. The experience uses a combination of cinematic transitions, subtle parallax-inspired movement, and highly polished interaction states to make the website feel alive.

### Animation Highlights
- **Hero video transitions** with animated video frame morphing
- **Scroll-triggered storytelling sections** that reveal content as users explore
- **Premium hover-based card interactions** with real-time mouse tracking
- **Tilted Bento-style panels** with immersive media backgrounds
- **Custom clipping and masking** to create a distinct visual language
- **Carefully layered content** to produce depth and atmosphere
- **Staggered text animations** for editorial-style typography reveals
- **3D transform effects** that add depth without overwhelming performance

### Asset Architecture
The site is built around a rich asset library:
- **9 video assets** for hero and feature sections
- **13 images** for visual storytelling
- **5 custom fonts** for distinctive typography
- **Audio assets** for immersive experience
- All assets are optimized and loaded strategically to maintain performance

### Visual Design Direction
The website uses a bold, futuristic aesthetic with:

- **High-contrast color palettes** with deep blacks and vibrant accents
- **Custom typefaces** and editorial-style headings
- **Full-bleed media sections** for immersive impact
- **Dramatic spacing and composition** for visual hierarchy
- **Motion that supports storytelling** rather than distracting from it
- **Dark theme** with glowing blue and yellow accent colors

This gives the site a modern, award-worthy feel that is both visually rich and technically refined.

---

## Project Structure

```bash
src/
  App.jsx
  main.jsx
  index.css
  assets/
  components/
    About.jsx
    AnimatedTitle.jsx
    Button.jsx
    Contact.jsx
    Features.jsx
    Footer.jsx
    Hero.jsx
    Navbar.jsx
    Story.jsx
    VideoPreview.jsx
public/
  audio/
  fonts/
  img/
  videos/
```

### What each part does
- App.jsx: assembles the full-page experience and section flow
- components/: contains the UI building blocks for each major section
- index.css: global styles, animations, utility classes, and custom visual effects
- public/: stores fonts, images, videos, and audio assets used throughout the experience

---

## Key Sections

### Hero
The opening experience is designed to immediately impress. It uses video, bold typography, and animated transitions to establish a dramatic first impression.

### About
A storytelling-driven section that uses motion and imagery to create a premium, immersive narrative moment.

### Features
This area highlights interactive product cards and evolving media panels with rich motion feedback and stylish hover states.

### Story
A more expressive, atmospheric section that blends image composition with interactive tilt and mask-based effects.

### Contact
The closing section reinforces the polished visual identity and creates a strong final impression.

---

## Getting Started

### Install dependencies

```bash
npm install
```

### Run locally

```bash
npm run dev
```

Then open the local Vite URL shown in the terminal.

### Build for production

```bash
npm run build
```

---

## Development Notes

This project is built to feel like a polished product experience rather than a typical template. The styling and animation choices are intentionally expressive, with a strong focus on:

- Motion quality
- Visual rhythm
- Premium presentation
- Interactive detail
- Story-led design

If you want to adapt this project for your own portfolio or brand site, the structure is already set up to support a highly customized, high-impact experience.

---

## Final Impression

Xhentry is a showcase of modern web design, immersive animation, and premium UI craftsmanship. It was built to feel sleek, cinematic, and unforgettable — a project that demonstrates how strong visual thinking and careful interaction design can elevate a website into something truly exceptional.
