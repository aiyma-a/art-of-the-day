# Art of the Day

A small web page that sends you a "letter from the gallery" each day. Pick an age
(Renaissance, Baroque, Impressionism, Song, Ming, Qing or Edo Japan), watch a wax-sealed envelope open, and
read about one painting chosen for that day.

- One painting per era per day (the same all day, a new one tomorrow).
- Artworks and museum data come from [The Met Open Access API](https://metmuseum.github.io/) (no key needed).
- Single file, no build step: open `index.html` in a browser.

The era essays and the "fact of the day" templates are written in `index.html`.
Earlier design experiments are kept in `old-versions/`.

## Host it free with GitHub Pages
Repo **Settings → Pages → Deploy from a branch → `main` / `(root)`**.
