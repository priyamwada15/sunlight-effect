# Sunlight effect

A small **React** component that draws soft, drifting “sunlight” on a light background using **CSS gradients**, **blur**, and one shared **`@keyframes`** rule (per-ray distance via `--ray-dist`). Rays are hidden below the `md` breakpoint and respect **`prefers-reduced-motion`**.

**Inspiration:** **[Chloe Yan](https://www.chloeyan.me/)** and her site **[chloeyan.me](https://www.chloeyan.me/)** — especially the *Digital Spaces* piece **“Sunlight”**: [https://www.chloeyan.me/digital-spaces/sunlight](https://www.chloeyan.me/digital-spaces/sunlight).

A version of the effect also appears on [my portfolio](http://priyamwada.me/).

## Live demo

See it on the site: **[http://priyamwada.me/sunlight](http://priyamwada.me/sunlight)**.

## Run locally

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Widen the viewport to **768px+** to see the rays.

## Use in your own app

Copy `components/SunlightEffect.tsx` and the **`sun-ray-sway` / `.sun-ray`** rules from `app/globals.css` (or merge them into your global stylesheet). Render `<SunlightEffect />` inside a positioned parent (`relative` / `fixed`) over a light background.

This repo is separate from the portfolio: fork or clone it without changing the main site.
