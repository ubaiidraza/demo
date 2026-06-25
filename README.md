# Namaste Yoga Dubai — Homepage Concept

A single-page, premium homepage mockup built for client presentation.

## Stack
- React 18 + Vite
- Tailwind CSS (custom design tokens — see `tailwind.config.js`)
- Framer Motion (scroll-triggered reveals, text/card animations)
- GSAP (light use — hero "breathing rings" signature animation only)

## Run locally

```bash
npm install
npm run dev
```

Then open the local URL Vite prints (usually `http://localhost:5173`).

## Build for production

```bash
npm run build
npm run preview
```

## Structure

```
src/
  App.jsx                 → assembles all sections
  index.css               → Tailwind layers + global premium touches
  components/
    Navbar.jsx             → fixed nav, scroll-aware, mobile menu
    Hero.jsx               → hero copy + GSAP breathing-ring signature visual
    Benefits.jsx           → "Why Choose Us" — 6 cards
    Classes.jsx            → "Classes & Offerings" — 3 image cards
    BookingCTA.jsx         → dark moss CTA band
    Testimonials.jsx       → 3 testimonial cards
    Footer.jsx             → brand, quick links, booking CTA
```

## Design notes
- **Palette**: warm sand/off-white background, clay (terracotta-beige) and
  deep moss (sage green) as dual accents, warm ink-brown for text instead of
  pure black.
- **Type**: Cormorant (display serif, used for headings/eyebrows) paired with
  Jost (body sans). Loaded via Google Fonts in `index.html`.
- **Signature element**: the hero's concentric rings breathe in and out on a
  4s inhale / 4s exhale loop via GSAP — a literal nod to breathwork rather
  than decorative motion.
- Images are placeholder Unsplash photography — swap with the studio's real
  photography before client delivery.
- Respects `prefers-reduced-motion`.

## Before presenting to the client
- Replace Unsplash placeholder images in `Classes.jsx` with real studio photography.
- Swap booking button `href`s for the real booking flow / scheduling tool link.
- Confirm studio address/contact details if you want to extend the footer.
