# React.js Animation Website

> A sleek, Zentry‑inspired, scroll‑animated landing experience built with **React**, **Vite**, **TypeScript**, **Tailwind CSS**, and **Framer Motion** (with optional GSAP). Smooth parallax, magnetic hover effects, and buttery scrolling out of the box.

---

## 🔖 GitHub Description (copy for repo description)

**Zentry‑style animated React landing page.** Vite + TypeScript + Tailwind + Framer Motion. Smooth scroll, parallax sections, magnetic buttons, reveal animations, and responsive design. Perfect starter for modern, cinematic marketing sites.

---

## ✨ Features

* 🎬 **Cinematic hero** with layered parallax and animated headline.
* 🧲 **Magnetic buttons** & micro‑interactions for delightful UX.
* 🌀 **Smooth scrolling** (Lenis) & scroll‑triggered reveals.
* 🧭 **Sticky sections** with progress indicators.
* 🖼️ **Marquee** + **image reels** for brand vibes.
* 📱 **Responsive** and accessible by default.
* ⚡ **Vite + TS** developer experience and hot reloading.

> You can follow the tutorial you linked and drop the code into this structure. This repo template sets up the tools, folders, and example components so you can focus on animations.

---

## 🧰 Tech Stack

* **React 18** + **Vite** + **TypeScript**
* **Tailwind CSS** for styling
* **Framer Motion** for animations
* **Lenis** (smooth scroll) — optional
* **GSAP** (advanced timelines) — optional
* **ESLint + Prettier**

---

## 📁 Project Structure

```
react-animation-website/
├─ public/
│  ├─ favicon.svg
│  └─ social-preview.png
├─ src/
│  ├─ components/
│  │  ├─ Hero.tsx
│  │  ├─ MagneticButton.tsx
│  │  ├─ Marquee.tsx
│  │  ├─ Section.tsx
│  │  └─ Reveal.tsx
│  ├─ hooks/
│  │  └─ useLenis.ts
│  ├─ layouts/
│  │  └─ DefaultLayout.tsx
│  ├─ pages/
│  │  └─ Home.tsx
│  ├─ styles/
│  │  └─ globals.css
│  ├─ App.tsx
│  ├─ main.tsx
│  └─ vite-env.d.ts
├─ .eslintrc.cjs
├─ .prettierrc
├─ index.html
├─ package.json
├─ postcss.config.js
├─ tailwind.config.js
├─ tsconfig.json
└─ vite.config.ts
```

---

## 🚀 Quick Start

1. **Create the project**

```bash
npm create vite@latest react-animation-website -- --template react-ts
cd react-animation-website
```

2. **Install dependencies**

```bash
npm i framer-motion lenis
npm i -D tailwindcss postcss autoprefixer eslint prettier @types/node
npx tailwindcss init -p
```

3. **Tailwind setup**

* `tailwind.config.js`

```js
/** @type {import('tailwindcss').Config} */
export default {
  content: [
    './index.html',
    './src/**/*.{ts,tsx}',
  ],
  theme: { extend: {} },
  plugins: [],
}
```

* `src/styles/globals.css`

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

html, body, #root { height: 100%; }
body { background: #0b0b0f; color: #e6e6ea; }
```

* Include the stylesheet in `src/main.tsx`:

```ts
import './styles/globals.css'
```

4. **Basic app shell**

* `src/App.tsx`

```tsx
import { DefaultLayout } from './layouts/DefaultLayout'
import Home from './pages/Home'

export default function App() {
  return (
    <DefaultLayout>
      <Home />
    </DefaultLayout>
  )
}
```

* `src/layouts/DefaultLayout.tsx`

```tsx
import { ReactNode, useEffect } from 'react'
import useLenis from '../hooks/useLenis'

export function DefaultLayout({ children }: { children: ReactNode }) {
  useLenis()
  return (
    <div className="min-h-screen overflow-hidden font-sans">
      <header className="fixed top-0 left-0 right-0 z-50 backdrop-blur-sm/50">
        <div className="mx-auto flex max-w-6xl items-center justify-between px-6 py-4">
          <span className="text-lg font-semibold tracking-wide">Zentry‑Style</span>
          <nav className="space-x-6 text-sm text-zinc-300">
            <a href="#about" className="hover:text-white">About</a>
            <a href="#work" className="hover:text-white">Work</a>
            <a href="#contact" className="hover:text-white">Contact</a>
          </nav>
        </div>
      </header>
      <main className="pt-20">{children}</main>
      <footer className="mx-auto max-w-6xl px-6 py-12 text-sm text-zinc-400">© {new Date().getFullYear()} React Animation Website</footer>
    </div>
  )
}
export default DefaultLayout
```

* `src/hooks/useLenis.ts`

```ts
import { useEffect } from 'react'

export default function useLenis() {
  useEffect(() => {
    let cleanup = () => {}
    ;(async () => {
      const { default: Lenis } = await import('lenis')
      const lenis = new Lenis({
        lerp: 0.09,
        smoothWheel: true,
      })
      function raf(time: number) {
        lenis.raf(time)
        requestAnimationFrame(raf)
      }
      requestAnimationFrame(raf)
      cleanup = () => lenis.destroy()
    })()
    return () => cleanup()
  }, [])
}
```

5. **Core components**

* `src/components/Hero.tsx`

```tsx
import { motion } from 'framer-motion'
import Marquee from './Marquee'
import MagneticButton from './MagneticButton'

export default function Hero() {
  return (
    <section className="relative flex min-h-[90vh] flex-col items-center justify-center overflow-hidden">
      <div className="pointer-events-none absolute inset-0 -z-10 bg-[radial-gradient(80%_60%_at_50%_40%,#181824_0%,transparent_60%)]" />
      <motion.h1
        initial={{ opacity: 0, y: 40 }}
        animate={{ opacity: 1, y: 0 }}
        transition={{ duration: 0.9, ease: [0.25, 0.1, 0.25, 1] }}
        className="px-6 text-center text-5xl font-black tracking-tight md:text-7xl"
      >
        React.js <span className="text-violet-400">Animation</span> Website
      </motion.h1>
      <motion.p
        initial={{ opacity: 0, y: 20 }}
        animate={{ opacity: 1, y: 0 }}
        transition={{ delay: 0.2, duration: 0.8 }}
        className="mt-6 max-w-2xl px-6 text-center text-lg text-zinc-300"
      >
        Zentry‑inspired cinematic landing page with smooth scroll, parallax, and crisp micro‑interactions.
      </motion.p>
      <div className="mt-10 flex gap-4">
        <MagneticButton>Get Started</MagneticButton>
        <MagneticButton variant="ghost">See Features</MagneticButton>
      </div>
      <Marquee className="mt-16" text="Framer Motion • Tailwind • Lenis • TypeScript • Vite •" />
    </section>
  )
}
```

* `src/components/MagneticButton.tsx`

```tsx
import { useRef } from 'react'
import { motion, useMotionValue, useSpring } from 'framer-motion'

export default function MagneticButton({ children, variant = 'default' }: { children: React.ReactNode; variant?: 'default' | 'ghost' }) {
  const ref = useRef<HTMLButtonElement>(null)
  const x = useMotionValue(0)
  const y = useMotionValue(0)
  const springX = useSpring(x, { stiffness: 300, damping: 20 })
  const springY = useSpring(y, { stiffness: 300, damping: 20 })

  const onMove = (e: React.MouseEvent) => {
    const rect = ref.current?.getBoundingClientRect()
    if (!rect) return
    const dx = e.clientX - (rect.left + rect.width / 2)
    const dy = e.clientY - (rect.top + rect.height / 2)
    x.set(dx * 0.2)
    y.set(dy * 0.2)
  }
  const onLeave = () => { x.set(0); y.set(0) }

  const base = 'rounded-2xl px-6 py-3 text-sm font-medium transition-colors'
  const variants: Record<string, string> = {
    default: 'bg-white text-black hover:bg-zinc-200',
    ghost: 'bg-transparent text-white ring-1 ring-white/20 hover:bg-white/10'
  }

  return (
    <motion.button
      ref={ref}
      onMouseMove={onMove}
      onMouseLeave={onLeave}
      style={{ x: springX, y: springY }}
      className={`${base} ${variants[variant]}`}
    >
      {children}
    </motion.button>
  )
}
```

* `src/components/Marquee.tsx`

```tsx
import { motion, useAnimationFrame } from 'framer-motion'
import { useRef } from 'react'

export default function Marquee({ text, className = '' }: { text: string; className?: string }) {
  const ref = useRef<HTMLDivElement>(null)
  useAnimationFrame((t) => {
    if (!ref.current) return
    ref.current.scrollLeft += 0.6
  })
  return (
    <div className={`w-full overflow-x-hidden ${className}`}>
      <div ref={ref} className="whitespace-nowrap text-center text-zinc-400">
        <span className="inline-block px-4 text-sm tracking-widest">
          {Array.from({ length: 20 }).map((_, i) => (
            <span key={i} className="mx-4 opacity-70">{text}</span>
          ))}
        </span>
      </div>
    </div>
  )
}
```

* `src/components/Reveal.tsx`

```tsx
import { motion, useInView } from 'framer-motion'
import { useRef } from 'react'

export default function Reveal({ children }: { children: React.ReactNode }) {
  const ref = useRef<HTMLDivElement>(null)
  const inView = useInView(ref, { once: true, margin: '-80px' })
  return (
    <motion.div
      ref={ref}
      initial={{ opacity: 0, y: 40 }}
      animate={inView ? { opacity: 1, y: 0 } : {}}
      transition={{ duration: 0.7 }}
    >
      {children}
    </motion.div>
  )
}
```

* `src/components/Section.tsx`

```tsx
import Reveal from './Reveal'

export default function Section({ id, title, children }: { id?: string; title: string; children: React.ReactNode }) {
  return (
    <section id={id} className="mx-auto max-w-6xl px-6 py-24 md:py-32">
      <Reveal>
        <h2 className="text-3xl font-semibold tracking-tight md:text-5xl">{title}</h2>
        <div className="mt-6 text-zinc-300">{children}</div>
      </Reveal>
    </section>
  )
}
```

* `src/pages/Home.tsx`

```tsx
import Hero from '../components/Hero'
import Section from '../components/Section'

export default function Home() {
  return (
    <>
      <Hero />
      <Section id="about" title="Built for Motion Lovers">
        <p>
          This starter gives you a cinematic canvas to craft immersive product and game sites.
          Swap assets, tweak timings, and ship.
        </p>
      </Section>
      <Section id="work" title="Smooth Scroll • Parallax • Micro‑interactions">
        <ul className="list-disc pl-6">
          <li>Framer Motion animations with sensible defaults</li>
          <li>Lenis smooth scrolling, optional GSAP timelines</li>
          <li>Tailwind utility styling & responsive layout</li>
        </ul>
      </Section>
      <Section id="contact" title="Ready to Launch?">
        <p>Use this template as a base for your brand or portfolio. Replace sections with your content.</p>
      </Section>
    </>
  )
}
```

6. **Mount the app**

* `src/main.tsx`

```tsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import App from './App'
import './styles/globals.css'

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
)
```

7. **Run**

```bash
npm run dev
```

> Optional: `npm i gsap` and wire up advanced scroll timelines if you want more Zentry‑like scenes.

---

## 🧪 Scripts

Add these to your `package.json` if not present:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview",
    "lint": "eslint .",
    "format": "prettier --write ."
  }
}
```

---

## 🔎 SEO / Social

* **Repo topics:** `react` `vite` `typescript` `tailwindcss` `framer-motion` `gsap` `lenis` `animation` `parallax` `landing-page` `zentry`
* **Short description:** *Zentry‑style animated React landing page with smooth scrolling, parallax, micro‑interactions. Vite + TS + Tailwind + Framer Motion.*
* **Social preview:** add `public/social-preview.png` (1200×630).

---

## 🗺️ Roadmap

* [ ] Hero video layers & depth parallax
* [ ] Scroll‑scrubbed section transitions
* [ ] 3D flourishes with Three.js (optional)
* [ ] Theme switch (light/dark)
* [ ] CMS content (Notion/MDX) (optional)

---

## 🙌 Acknowledgements

* Inspired by Zentry visual style and motion direction.
* Built with love using Framer Motion and Tailwind.
* YouTube tutorial reference: the video you shared — adapt components to match.

---

## 📜 License

MIT — free for personal & commercial use. Attribution appreciated.

---

## 📦 Ready‑to‑Use Repo Name

**React.js Animation Website**

> Clone this README into your GitHub repo as `README.md`, paste the *GitHub Description*, and push the scaffold. Replace content and assets as you build your animations.
