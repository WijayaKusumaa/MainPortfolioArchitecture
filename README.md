<div align="center">

# ✦ Wijaya Portfolio

**A premium interactive developer portfolio built with Next.js, React, Three.js, and modern web technologies.**

Designed as a cinematic single-page experience combining immersive storytelling, fluid animations, and high-performance engineering.

![Portfolio Preview](hero.png)

</div>

---

# 📖 Overview

This repository contains the source code of my personal portfolio website.

Rather than being a traditional portfolio, this project is designed as an interactive digital experience where every section is handcrafted with performance, motion design, and user interaction in mind.

The architecture emphasizes scalability, maintainability, and modern frontend engineering while preserving exceptional user experience across desktop and mobile devices.

---

# ✨ Features

- ⚡ Next.js App Router Architecture
- 🎬 Cinematic Scrollytelling Experience
- 🎨 Custom Motion Design using Framer Motion
- 🖱 Premium Dual-Layer Cursor
- 🌊 Smooth Momentum Scrolling (Lenis)
- 📱 Fully Responsive Layout
- 🚀 Optimized for Lighthouse Performance
- 🧩 Modular Component Architecture
- 🎯 SEO Optimized
- ⚙️ Production Ready

---

# 🏗 Architecture

```text
src/
│
├── app/
│   ├── components/
│   ├── hooks/
│   ├── lib/
│   ├── styles/
│   ├── page.tsx
│   └── layout.tsx
│
├── public/
│   ├── sequence/
│   ├── images/
│   └── icons/
│
└── ...
```

The project follows a component-driven architecture where every visual section is isolated into reusable modules with minimal coupling.

---

# ⚙ Core Technologies

| Technology | Purpose |
|------------|----------|
| Next.js | Application Framework |
| React | UI Rendering |
| TypeScript | Type Safety |
| Tailwind CSS | Styling System |
| Framer Motion | Motion & Animation |
| Lenis | Smooth Scrolling |
| Three.js | WebGL Experience |
| GSAP *(optional)* | Advanced Animation |

---

# 🚀 Experience Flow

```text
Loading
      │
      ▼
Hero Scrollytelling
      │
      ▼
Interactive Philosophy
      │
      ▼
Tech Stack Showcase
      │
      ▼
Statistics
      │
      ▼
Selected Works
      │
      ▼
Contact
```

Each section has its own rendering strategy and animation lifecycle while remaining synchronized through Framer Motion and Lenis.

---

# 📦 Component Architecture

---

# 🎬 Hero Scrollytelling

**Component**

```text
src/app/components/HeroScrollytelling.tsx
```

> A cinematic introduction powered by canvas rendering, image sequences, and scroll-driven interactions.

<div align="center">

![Hero Section](hero.png)

</div>

### ✨ Technical Workflow

- Preloads **150 high-resolution frames** into memory.
- Uses an HTML5 Canvas for smooth rendering.
- Synchronizes animation with scroll progress.
- Adds interactive mouse-driven parallax.
- Optimized rendering pipeline for high FPS.

### 🚀 Highlights

- 🎥 150 Frame Sequence
- 🖱 Interactive Mouse Parallax
- 📜 Scroll Driven Animation
- ⚡ GPU Optimized Canvas
- 🎨 Cinematic Storytelling

---

# 💻 Tech Stack Showcase

**Component**

```text
src/app/components/TechStackShowcase.tsx
```

> A responsive technology showcase highlighting the engineering ecosystem behind every project.

<div align="center">

![Tech Stack Showcase](techstack.png)

</div>

### ✨ Technical Workflow

- Dynamic reusable card system.
- Custom SVG technology icons.
- Brand-inspired color palette.
- Hover animations powered by Framer Motion.
- Responsive CSS Grid layout.

### 🚀 Highlights

- ⚛ React Ecosystem
- 🟦 TypeScript
- 🎨 Animated Cards
- 🌈 Brand Colors
- 📱 Responsive Layout

---

# 🧠 Interactive Philosophy & Statistics

**Components**

```text
InteractivePhilosophy.tsx
StatsSection.tsx
```

> Interactive typography and animated statistics powered by spring physics.

<div align="center">

![Interactive Philosophy](philosophy.png)

</div>

### ✨ Technical Workflow

- Splits text into individual word tokens.
- Tracks cursor position in real time.
- Applies spring-based magnetic movement.
- Animates statistics when entering viewport.
- Uses lightweight Framer Motion hooks.

### 🚀 Highlights

- 🧲 Magnetic Typography
- 🎯 Cursor Tracking
- 🌊 Spring Physics
- 📈 Animated Statistics

---

# 🧩 Selected Works

**Component**

```text
src/app/components/BentoGrid.tsx
```

> A modern Bento Grid presenting featured projects with immersive navigation.

<div align="center">

![Bento Grid](bentogrid.png)

</div>

### ✨ Technical Workflow

- Masonry-inspired CSS Grid.
- Next.js Image Optimization.
- Lazy loading for screenshots.
- Animated transitions using AnimatePresence.
- Responsive navigation layout.

### 🚀 Highlights

- 🖼 Bento Grid
- 🚀 Lazy Loading
- ⚡ Image Optimization
- 🎬 Motion Navigation

---

# 📬 Contact Experience

**Component**

```text
src/app/components/Contact.tsx
```

> A minimalist contact interface featuring glassmorphism and responsive interactions.

<div align="center">

![Contact Section](footer.png)

</div>

### ✨ Technical Workflow

- Controlled React form state.
- Dynamic validation.
- Animated CTA button.
- Responsive layout.
- Dynamic footer generation.

### 🚀 Highlights

- ✨ Glassmorphism
- 📨 Contact Form
- 🎨 Animated CTA
- 📱 Responsive Design

---

# 🚀 Performance

This project prioritizes frontend performance through:

- Lazy Loading
- Image Optimization
- Motion Optimization
- Code Splitting
- Tree Shaking
- Static Asset Caching
- Responsive Rendering
- Component Isolation

---

# 🎯 Design Philosophy

The interface follows several core engineering principles:

- Minimalism
- Motion First
- Performance Driven
- Accessibility
- Scalability
- Modern UI
- Clean Engineering

Every interaction is intentional.

Every animation serves a purpose.

Every component is designed for reuse.

---

# 💻 Development

```bash
npm install

npm run dev
```

Production

```bash
npm run build

npm start
```

---

# ⭐ Tech Highlights

- Modern React Patterns
- Next.js App Router
- Motion Architecture
- Modular Component System
- Server Components
- Client Components
- Responsive Design
- Production Ready Codebase

---

# 📄 License

This project is licensed under the MIT License.

---

<div align="center">

### Designed & Developed by **Wijaya Kusuma**

Crafting immersive web experiences through modern frontend engineering.

</div>
