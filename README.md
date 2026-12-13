# personal_site

Source for [dannycollinson.com](https://dannycollinson.com), a one-page personal site styled like a research paper.

## Layout

- `index.html`: the whole site, including its CSS and a small script for the light/dark toggle and the nav that highlights the current section. There is no build step and nothing is loaded from other sites.
- `fonts/`: Newsreader, self-hosted as variable WOFF2 files (roman and italic, with optical size 6–72 and weight 300–700), cut down to Latin characters, plus its license (`OFL.txt`). Before using a character outside Latin-1 or common punctuation, check that the subset includes it.
- `images/`: figures (640px-wide WebP), the headshot (`profile_photo.webp` for the page, `profile_photo.jpg` for link previews), and the Apple touch icon.
- `assets/Danny_Collinson-resume.pdf`: the résumé linked from the sidebar.
- `favicon.ico`, `CNAME`: the favicon and the custom domain.

## Preview locally

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>. Opening `index.html` directly in a browser also works.

## Editing

- **Colors** are CSS variables at the top of `index.html`. The light theme is in `:root` and the dark theme (the default) is in `[data-theme="dark"]`.
- **Adding a figure:** resize the image to a 640px-wide WebP, for example with Pillow:

  ```sh
  python3 -c "from PIL import Image; im = Image.open('photo.jpg').convert('RGB'); im.resize((640, round(im.height * 640 / im.width))).save('images/photo.webp', quality=80)"
  ```

  Then copy an existing `<figure class="fig">` block and renumber the figure captions that follow it.
- **Print:** the `@media print` rules at the end of the stylesheet turn the page into a plain résumé. Check them after layout changes.

## Deployment

GitHub Pages publishes the root of the `trunk` branch to dannycollinson.com. Anything merged into `trunk` goes live.
