# Loopstack

A full-viewport, single-screen **"footer hero"** landing moment on a pure black background. A looping
flower video fills the bottom of the screen and fades into the page through a soft black gradient.
A serif headline and a pill "Book a demo" button sit near the top; a centered footer block and a
massive **Loopstack** wordmark anchor the composition. White text on black with a single neon-green
accent (`#39FF14`).

Built as a **single self-contained `index.html`** — no build step, no framework, no bundler, no JS libraries.

🔗 **Live demo:** _add your Vercel URL here_

---

## ✨ Highlights

- **Masked entrance reveals** — the headline reveals word-by-word (slide up + un-blur from a mask)
  and the giant wordmark reveals letter-by-letter (slide in from the left + un-blur), both built
  with hand-rolled DOM splitting and CSS keyframes.
- **Custom glassmorphism cursor** — an outlined ring that tracks the pointer instantly, plus a
  lagging frosted-glass pill reading "SAY HELLO!" driven by LERP physics in a `requestAnimationFrame`
  loop; hovering the button hides the pill and expands the ring.
- **Cinematic video backdrop** — a looping, auto-playing flower video faded into pure black via a
  blurred gradient overlay.
- **Pulsing neon status dot** — a layered glow + expanding-wave animation on the CTA button.
- **Single non-scrolling screen** — a fixed, precisely layered composition (`z-index` stack from the
  background video up to the cursor pill).

## 🛠 Tech Stack

| Layer | Choice |
|-------|--------|
| Markup & styling | Hand-written HTML + CSS (keyframes, glassmorphism, `backdrop-filter`) |
| Interactivity | Vanilla JavaScript (no libraries) |
| Typefaces | Playfair Display + Outfit (Google Fonts), General Sans (Fontshare) |

## 🚀 Running locally

This page uses a plain script (no ES modules), so it will mostly work from `file://` — but
`backdrop-filter` and video autoplay are more reliable over **HTTP**. Any static server works:

```bash
npx serve .
# or
python -m http.server 5173
```

Then open the printed `http://localhost:...` URL.

> Note: the background video and gradient overlay are loaded from a remote asset bucket,
> so an internet connection is required.

## 📦 Deployment

Deployed as a static site on Vercel:

```bash
vercel --prod
```

No configuration needed — Vercel serves the single `index.html` as-is.

## 📁 Structure

```
loopstack/
├── index.html    # The entire site — markup, styles, and scripts
└── README.md
```

## 📄 License

Released under the MIT License. Video and imagery are used for portfolio purposes only.

---

<p align="center">Designed & built with care.</p>
