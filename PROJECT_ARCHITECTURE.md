# Project Architecture Map: Wijaya Portfolio

Welcome to the architectural blueprint of the **Wijaya Portfolio**. This document outlines the technical design, React component architecture, and the logic driving every section of your portfolio site.

---

## 🧭 System Overview & Core Layout

The overall page layout is composed in `src/app/page.tsx` and wrapped inside the root layout `src/app/layout.tsx`. It implements a single-page scrolling structure, structured with premium animation and layout libraries:

- **Smooth Scrolling Engine**: Enabled globally at the layout level via `src/app/components/SmoothScroll.tsx` utilizing **Lenis** with a custom lerp value (`0.07`), ensuring momentum-based scrolling.
- **Dual-Layer Custom Cursor**: Controlled by `src/app/components/CustomCursor.tsx` using spring physics (`useSpring`) and `mix-blend-difference` to maintain visibility against any background.
- **Routing & Transitions**: Routed through Next.js App Router with page fade transitions powered by Framer Motion's `AnimatePresence` in `src/app/components/PageTransition.tsx`.

---

## 📦 Section-by-Section Architectural Analysis

### 1. Hero / Scrollytelling Canvas
* **Control Component**: `src/app/components/HeroScrollytelling.tsx`
* **Sub-components**: `src/app/components/NeuralCore.tsx` (pulsing loading SVG)

![Hero Section](./public/docs/hero.png)

#### Technical Workflow:
- **Image Preloading**: A React `useEffect` preloads 150 static JPEG frames (`/sequence/frame-001.jpg` to `frame-150.jpg`) into memory, updating a local state percentage.
- **Canvas Rendering**: An HTML5 `<canvas>` element sits fixed in the background. The preloaded frames are painted onto the canvas using a high-performance 2D context drawing function (`drawFrame`).
- **Kinetic Linkage**: The active frame index is derived using a combination of the user's vertical scroll position (`useScroll` progress) and their horizontal mouse cursor coordinates (`useMotionValue` linked to mouse moves), creating an interactive 3D effect.

---

### 2. Tech Stack Showcase
* **Control Component**: `src/app/components/TechStackShowcase.tsx`

![Tech Stack Showcase](./public/docs/techstack.png)

#### Technical Workflow:
- **Card Matrix**: Renders a custom grid representing your core engineering expertise (JavaScript, TypeScript, React, Next.js, WebGL, etc.).
- **Visual Design**: Utilizes custom SVGs for crisp icons and subtle alpha backgrounds (`rgba(..., 0.08)`) matching each technology's brand colors.
- **Micro-interactions**: Hovering over a card activates a border-glow transition and a lift effect (`group-hover:-translate-y-1`) for a responsive tactile feel.

---

### 3. Interactive Philosophy & Stats
* **Control Component**: `src/app/components/InteractivePhilosophy.tsx` & `src/app/components/StatsSection.tsx`

![Philosophy and Stats](./public/docs/philosophy.png)

#### Technical Workflow:
- **Magnetic Typography (`InteractivePhilosophy`)**:
  - The sentence is split into individual word tokens.
  - Every word tracks its own position and monitors the mouse coordinates via `useMotionValue`.
  - Proximity is calculated, and words within a threshold are dynamically displaced using spring physics (`useSpring` with `stiffness: 150` and `damping: 15`), generating an attraction/repulsion magnetic field.
- **Numerical Stats Counters (`StatsSection`)**:
  - Counts up key stats (e.g. Years of Experience, Projects Completed).
  - Uses Framer Motion's `useInView` to detect when the user scrolls the section into view.
  - Once visible, a spring-driven counter animates the text contents incrementally from `0` to the target value.

---

### 4. Bento Grid (Selected Works)
* **Control Component**: `src/app/components/BentoGrid.tsx`

![Bento Grid](./public/docs/bentogrid.png)

#### Technical Workflow:
- **Grid Layout**: A CSS Grid layout with varying column spans (`col-span-8`, `col-span-4`) creating a masonry-style visual hierarchy.
- **Next.js Image Optimization**: Built-in screenshot previews use Next.js's `<Image />` component with `fill` and responsive `sizes` configurations to enforce lazy-loading, caching, and Brotli compression, optimizing LCP (Largest Contentful Paint).
- **Navigation Overlay**: Clicking on a grid item triggers a smooth slide-out and replaces the grid with category-specific dashboards (e.g., standard projects vs WebGL experiences) using Framer Motion `AnimatePresence` for exit animations.

---

### 5. Contact Form & Footer
* **Control Component**: `src/app/components/Contact.tsx`

![Contact Section](./public/docs/footer.png)

#### Technical Workflow:
- **Input State Handling**: Employs standard React state management to control input values, error messages, and submission loading states.
- **Visual Styling**: Glassmorphic inputs with deep black overlays, glowing purple-to-orange submit buttons, and clean border focus animations.
- **Footer**: Generates copyright details dynamically (`new Date().getFullYear()`) and provides custom clean link targets linked directly into the scroll navigation layout.
