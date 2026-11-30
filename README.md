# ramblingbox.com

The live Rambling Box Creative site: a finished static copy (HTML, images, videos). No build step.

- Hosting: Vercel, framework "Other", no build command, output = repo root.
- `vercel.json` sends every page route to `index.html` and caches `/cdn/` files.
- Images and videos live in `/cdn/`. Contact links go to barry@ramblingbox.com.
- Original Manus-era React source: `ramblingbox/ramblingbox` (reference only, not deployed).

To change the site, edit the files here (an AI coding tool works well), commit to `main`, and Vercel publishes it.
