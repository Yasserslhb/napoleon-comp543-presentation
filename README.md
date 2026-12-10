# Napoleon in COMP543L — Project Presentation

Single-page web presentation for the COMP543 project **Marmont_Solution_v1.0.0**:
an encrypted Word-document message hidden inside an ordinary image, secured with
Napoleon's 1809 cipher to General Marmont.

**Live:** https://napoleon-comp543-bz36.zai-ai.site

## Contents

| File | Purpose |
| --- | --- |
| `index.html` | The complete presentation — fully self-contained (inline CSS, inline SVG, data-URI assets). No external dependencies, works offline. |

## Features

- Dark / light theme toggle
- Scroll-snap sections with dot navigation and keyboard hints
- Sections: background cipher, solution package (key.tsv), problem statement,
  encryption pipeline, NAPOLEON1 envelope, steganography, and more

## How to use

Open `index.html` in any modern browser — no build step, no server required.

## Deploy notes

Served as a static site (single `index.html` at the root). Any static host works:
GitHub Pages, Vercel, Netlify — just serve the file as `index.html`.
