# Arunav Harilal — research portfolio

Live site: https://arunavh.github.io

Plain static site (HTML + CSS + a little JS, no build step), served by GitHub Pages from the `main` branch root.

## Structure
- `index.html` — the whole site. Sections: hero (live Miura-ori fold simulation), research directions, project data sheets (filterable), publications, experience, honours, life, contact.
- `assets/` — compressed images (JPEG, under ~300 KB each) and short silent MP4 clips.

## Updating
- **New project:** copy an `<article class="sheet">` block (big case study) or a `<div class="mc">` card (small), set `data-t` to one or more of `bio`, `morph`, `field`, `hri` so the filters pick it up.
- **New publication:** add a row to the `pubs` array near the bottom of `index.html`.
- **Images:** keep the longest side ≤ 1400 px; host long videos on YouTube and embed them.
