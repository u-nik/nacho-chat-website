# Nacho website

Landing page for [Nacho](https://github.com/u-nik/nacho-chat), the open source team chat.
Live at https://u-nik.github.io/nacho-chat-website/.

Plain HTML and CSS: no build step, no JavaScript, no tracking, no requests to third parties.
GitHub Pages serves the `main` branch as it is.

| File | Contents |
|---|---|
| `index.html` | Start page |
| `impressum.html`, `datenschutz.html` | Legal notice and privacy policy (German) |
| `style.css` | Styles shared by all pages |
| `fonts/` | Press Start 2P, served from this site (SIL Open Font License, `fonts/OFL.txt`) |

To look at it locally, run `python3 -m http.server` in this folder and open http://localhost:8000.

Still open: replace the placeholders marked with `<mark>` in `impressum.html` and `datenschutz.html`.
