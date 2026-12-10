# cruzdavis.com

Personal website of Cruz Davis, built with Jekyll and hosted on GitHub Pages.

- Each page lives in its own folder as `index.html` (e.g. `research/publications/index.html`).
- The menu is set in `_config.yml` under `nav:`.
- Styles are in `assets/style.css`; the shared page frame is `_layouts/default.html`.
- The CV is `assets/cruz-davis-cv.pdf`. Replace that file to update it.
- Photos go in `images/`. A photo appears on the site only once its file exists:

| File name | Where it shows |
|---|---|
| `images/home.jpg` | Home page, next to the intro |
| `images/research.jpg` | Research page (“On an archeological dig with Sadie-Bug.”) |
| `images/teaching.jpg` | Teaching page (slap-bass photo) |
| `images/pets-1.jpg` … `images/pets-7.jpg` | Fun Stuff gallery, in the order of the captions there |
| `images/mtr.jpg` | Past Events page, under the MTR 2024 Workshop heading |
| `images/banner.jpg` | Banner strip on Publications and all MTR pages (`banner: true` in a page header) |
