# TGM Financial Group website

Static site for TGM Financial Group (credit repair by Tyasia Mims). No build step.

- `index.html` — the whole site (Home + Meet the CEO views, styles and scripts inline)
- `assets/` — logo, photos, client results, cheetah-print tiles, video
- `vercel.json` — clean URLs and image caching

## Deploy on Vercel
Import this repo in Vercel. Framework preset: **Other**. No build command, output directory: root.

## Editing
- Products and Beacons checkout links: the `products` array near the bottom of `index.html`
- Client results: the `<figure class="shot">` items in the Results section
