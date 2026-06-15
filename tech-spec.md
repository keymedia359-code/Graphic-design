# Key Media Designers — Technical Specification

## Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| gsap | ^3.12 | ScrollTrigger, SplitText character animations, marquee transforms |
| lenis | ^1.1 | Smooth scroll with inertia |
| imagesloaded | ^5.0 | Preloader gate — fires completion when all images loaded |
| lucide-react | ^0.460 | Client logo SVGs (brand-icon abstraction), social icons |

**Fonts**: Poppins (700), Inter (400), Space Mono (400) — loaded via Google Fonts CSS link in `index.html`.

**Dev server**: Vite (`vite`) with the `@vitejs/plugin-react` plugin.

---

## Component Inventory

### Layout

| Component | Source | Notes |
|-----------|--------|-------|
| Navigation | Custom | Fixed top bar; transparent → visible on scroll. Mobile: hamburger → full-screen overlay. |
| Footer | Custom | Three-column grid: logo / nav links / social icons. Off-white background. |
| Preloader | Custom | Full-screen overlay (z-index 9999). Fades after `imagesloaded` resolves. |
| CustomCursor | Custom | Fixed div (z-index 999). Two modes: default dot ring, expanded circle on interactive hover. |

### Sections

| Component | Notes |
|-----------|-------|
| HeroSection | Split 2-col grid. Left: scramble headline + body text. Right: two overlapping portrait images with parallax. |
| IntroStatement | Full-width display heading (scramble) + 2-col link grid below. |
| FeaturedWork | 2×2 grid of WorkCard components. Section heading + 4 cards with scroll-triggered entrance. |
| DotPatternTypography | Decorative. Rendered via Canvas or SVG dot-grid. No interactivity. |
| ClientLogos | Infinite horizontal marquee on purple background. 5 SVG logos repeated. |
| ClientNames | Infinite horizontal marquee on white background. Text items with teal bullets. |
| AboutSection | 2-col grid. Left: image with parallax zoom. Right: scramble heading + body text. |
| BrandMarquee | Full-viewport-height vertical infinite marquee. "Key Media" at display scale, clipped. |
| ServicesSection | Vertical stack of 3 ServiceCard components. |
| ContactCTA | 2-col grid. Left: scramble heading. Right: contact form (name, email, message, submit). |

### Reusable Components

| Component | Source | Used By |
|-----------|--------|---------|
| ScrambleText | Custom | Hero, Intro, About, Contact headings — character scramble reveal animation |
| Marquee | Custom | ClientLogos, ClientNames, BrandMarquee — infinite scroll wrapper |
| WorkCard | Custom | FeaturedWork (×4) — glass morphism overlay with hover fade |
| ServiceCard | Custom | ServicesSection (×3) — 2-col layout: label + bullet list + CTA |
| Button | Custom | ServiceCard CTAs, Contact submit, nav links — fill-from-bottom hover |

### Hooks

| Hook | Purpose |
|------|---------|
| useLenis | Initialize Lenis smooth scroll, expose instance for scroll-to nav, sync with GSAP ScrollTrigger |
| useScrollAnimation | Reusable GSAP ScrollTrigger setup for fade/slide/scale entrance animations |

---

## Animation Implementation

| Animation | Library / Approach | Implementation | Complexity |
|-----------|-------------------|----------------|------------|
| Character scramble text reveal | GSAP + Custom | **Custom ScrambleText class** (not SplitText). Each char cycles through random symbols (!@#$%^&* etc.) via `setInterval` before resolving, staggered 200ms per char. Triggered once on viewport entry via IntersectionObserver. | 🔒 High |
| Portrait image parallax (Hero) | GSAP ScrollTrigger | ScrollTrigger scrub on Hero section. Image 1: `x: 0 → 200`, `scale: 1.2 → 1.0`. Image 2: `y: 0 → 400`, `scale: 1.2 → 1.0`. | Medium |
| About image parallax zoom | GSAP ScrollTrigger | ScrollTrigger scrub on About image: `scale: 1.2 → 1.0` over section scroll range. | Low |
| Work card scroll entrance | GSAP ScrollTrigger | Left cards: `x: -100 → 0`, `opacity: 0 → 1`. Right cards: `x: 100 → 0`, `opacity: 0 → 1`. Duration 1000ms, ease `power4.inOut`. | Low |
| Service card entrance | GSAP ScrollTrigger | Fade + slide up with stagger (100ms between cards). | Low |
| Infinite horizontal marquee | CSS @keyframes | Two identical content sets in flex row. `@keyframes` translateX from `0%` to `-50%`. `animation: marquee 30s linear infinite`. No JS needed. | Low |
| Infinite vertical marquee | CSS @keyframes | Same pattern, translateY from `0%` to `-50%`. Used in BrandMarquee. | Low |
| Button hover fill | CSS | Pseudo-element `::after` with `background: #7544D7`, `height: 0% → 100%`, `transform-origin: bottom`, `transition: 500ms cubic-bezier(0.86, 0, 0.07, 1)`. | Low |
| Card hover overlay fade | CSS | Inner overlay `opacity: 1 → 0`, `transition: opacity 500ms`. | Low |
| Preloader fade-out | GSAP | After `imagesloaded` event: tween opacity to 0 over 600ms, then `display: none`. | Low |
| Nav fade-in | GSAP | Timeline chained after preloader exit: nav opacity 0 → 1, 400ms. | Low |
| Custom cursor follow | requestAnimationFrame | Track `mousemove` coords, lerp position in rAF loop (0.15 factor). Hover mode toggled on `mouseenter/mouseleave` of `[data-cursor-hover]` elements. | Medium |
| Smooth scrolling | Lenis | Lenis instance wraps the page. ScrollTrigger proxy set up via `lenis.on('scroll', ScrollTrigger.update)` and `gsap.ticker.add((time) => lenis.raf(time * 1000))`. | Low |

---

## State & Logic Plan

### Lenis ↔ GSAP ScrollTrigger Bridge

Lenis must feed its scroll position into GSAP's ScrollTrigger for all scroll-linked animations to work. On Lenis init:

1. `lenis.on('scroll', ScrollTrigger.update)` — pushes Lenis scroll to ScrollTrigger.
2. `gsap.ticker.add((time) => lenis.raf(time * 1000))` — drives Lenis from GSAP's ticker.
3. `gsap.ticker.lagSmoothing(0)` — disables lag smoothing to prevent jumpiness.

Navigation `scrollTo` calls use `lenis.scrollTo(target)` instead of native `scrollIntoView`.

### Preloader Orchestration

Three-phase sequence gated by `imagesloaded`:

1. **Load**: `imagesloaded(document.body, callback)` waits for all `<img>` elements.
2. **Exit**: Preloader overlay fades out (GSAP, 600ms).
3. **Reveal**: Nav fades in (400ms), hero scramble text triggers, scroll is unlocked.

All scroll-linked ScrollTriggers are created only after preloader exit to avoid measuring images while they're still loading (prevents incorrect trigger positions).

### Custom Cursor — Dual Mode

- **Default**: Small circle (~12px), mix-blend-mode difference.
- **Hover**: Expands to ~80px circle with "View" text (on WorkCards) or just expands (on buttons/links).
- Mode toggled via event delegation on `[data-cursor-hover]` attribute. Cursor position updated via rAF with linear interpolation (lerp factor 0.15) for smooth trailing.

### ScrambleText — Trigger Management

Each ScrambleText instance registers its own IntersectionObserver (threshold: 0.5). On first intersection, the scramble sequence fires and the observer disconnects (plays once only, not on re-entry). The scramble uses `setInterval` per character (not GSAP) because the effect requires rapid character swaps rather than interpolated values.

---

## Other Key Decisions

### Dot Pattern Typography — Canvas vs DOM

The decorative dot-grid text ("KEY MEDIA DESIGNERS" as 5×7 dot matrices) is implemented as a **Canvas element**, not DOM elements. Each letter is mapped to a 5×7 boolean grid, drawn as filled circles on a 2D canvas. This avoids creating hundreds of DOM nodes and keeps the section lightweight. The canvas is rendered once on mount; no animation or re-render needed.

### Marquee Implementation — Pure CSS

All three marquees (Client Logos, Client Names, Brand) use CSS `@keyframes` with duplicated content, not JS-based animation. This is more performant for continuous infinite motion and avoids drift that can accumulate with JS timer-based approaches. The duplicate-content technique (two identical sets side-by-side) ensures seamless looping without gaps.

### Work Card Hover — CSS-Only

The glass morphism overlay fade on WorkCard hover is pure CSS (`transition: opacity 500ms`). No JS event handling needed. The overlay uses `backdrop-filter: blur(20px)` with a semi-transparent white background.

### Asset Loading Strategy

All images use standard `<img>` tags with `loading="lazy"` except the hero portraits (loaded eagerly as they're above the fold). The preloader uses `imagesloaded` with `{ background: true }` to also catch CSS background images on WorkCards. WebP format is preferred with JPEG fallback via `<picture>` element.
