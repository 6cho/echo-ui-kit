# Echo UI Kit

A hub of front-end dev tools: palette building, contrast checks, theme mapping, CSS generators,
and live page inspection. It ships as a browser extension side panel and as a hosted web app, both
built from the same shared packages.

**[echo-ui-kit.vercel.app](https://echo-ui-kit.vercel.app)**: the web build, with no install
needed. The page-inspection tools are extension-only (see below).

---

## Tools

| Group | Tool | What it does |
|---|---|---|
| Palette | **Palette** | Build a palette from a color or an image |
| | **Contrast** | Check color pairs, or text over a screenshot |
| | **Theme** | Map the palette into light and dark, side by side |
| | **Export** | Copy as CSS, Tailwind, SCSS, or JSON: full 100–900 ramps plus role-named aliases |
| CSS | **Gradient** | Linear, radial, and conic, with live stops |
| | **Box** | Size, corners, and shadow on one element |
| | **Filter** | Blur, saturate, invert, and the rest |
| Motion | **Easing** | Drag a cubic-bezier curve and watch it run |
| Page | **Inspect page** | Box model, colors, and fonts from the live tab *(extension only)* |
| | **Drift** | Find colors that nearly match your saved palette |
| Library | **Saved** | Your saved colors and palettes |

Several tools can be open side by side, in as many panels as the width allows.

## Extension vs. web

The extension and the web app mount the same `AppShell` from `packages/ui`. They differ only in
the adapters they pass in:

- **Storage:** `chrome.storage` in the extension, `localStorage` on the web.
- **Page inspector:** only the extension supplies one. A hosted page can't reach into another
  origin's DOM, so rather than shipping broken tools, the shell drops the page tools from the
  switcher when no inspector is present. On the web, Drift works on pasted CSS instead of the
  live tab.

That asymmetry is why the adapter boundary exists.

## Layout

```
packages/
  tools-core/       pure color/CSS logic (no DOM, no platform APIs)
  ui/               React components; storage and page access come in through adapters
  adapters/         platform-agnostic interfaces (StorageAdapter, PageInspector)
  tailwind-config/  shared design tokens
  tsconfig/         shared tsconfig bases
apps/
  extension/        WXT (Manifest V3) side panel + content script
  web/              Vite + React build, deployed to Vercel
```

## Develop

```
pnpm install
pnpm dev          # runs both apps through turbo
```

- **Web:** open the URL Vite prints.
- **Extension:** load the dev build WXT prints as an unpacked extension (`chrome://extensions`
  → Developer mode → Load unpacked), then open the Echo UI Kit side panel.

Other scripts: `pnpm build`, `pnpm check-types`, `pnpm lint` (Biome), and `pnpm format`.
