# Selected work

Front-end and interaction design projects. Each folder is a complete piece: live site, source code and a write-up of the decisions behind it.

| Project | What it is | Built with | Live |
|---|---|---|---|
| [**Maison Linteau**](./maison-linteau) | Identity, art direction and a working shop for a fictional independent fashion house | HTML · CSS · JavaScript, plus a Next.js 16 version | [View site](./maison-linteau/) |

---

## Maison Linteau

*Fashion is not a uniform.*

A *linteau* is the beam over a doorway: it carries the load so the opening can exist. The house makes "clothes that stand up the way buildings do", and the whole site is designed around that line. Campaign photography is graded to monochrome and set among post-war concrete. Pages are composed by hand like printed spreads, and the shop is arranged by "rooms" rather than seasons.

**Highlights**
- A split editorial hero composed like a magazine spread: the headline on paper, the campaign photograph on the other half, a detail crop placed across the seam.
- A scroll-driven lookbook that pins and moves sideways on desktop, and becomes a native swipe on phones.
- A working shop: filters, sort, search, quick view, size guide, stock per size and colour, a bag that survives reloads, and a demo checkout.
- Light and dark modes. Dark is designed as a photographic negative, and the switch spreads from the button using the View Transitions API.
- Built for accessibility from the start: keyboard-operable radio groups, focus-trapped dialogs, inert closed overlays, live announcements and reduced-motion support.
- Two builds from one catalogue: a single 187 KB `index.html` with no framework, and a Next.js 16 / React 19 / TypeScript / Tailwind v4 / Framer Motion / Zustand app.

→ [Full write-up and run instructions](./maison-linteau)

---

## How this repository is organised

```
maison-linteau/
  index.html      the live site: one self-contained file
  source/         editable source for index.html (HTML, CSS, JS) and its build script
  nextjs/         the same site as a Next.js App Router project
  README.md       project write-up
```

New pieces will get a folder of their own at the top level, with the same layout.

## Credits

Photography in Maison Linteau comes from Unsplash contributors and is used under the [Unsplash License](https://unsplash.com/license). Maison Linteau is a fictional brand created for this portfolio. No products are sold.
