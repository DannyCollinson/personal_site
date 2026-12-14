# personal_site

Source for [dannycollinson.com](https://dannycollinson.com), a one-page personal site styled like a research paper.

## Layout

- `index.html`: the whole site, including its CSS and a small script for the light/dark toggle and the nav that highlights the current section. There is no build step and nothing is loaded from other sites.
- `fonts/`: Newsreader, self-hosted as variable WOFF2 files (roman and italic, with optical size 6–72 and weight 400–600, the only weights the page uses), cut down to Latin characters, plus its license (`OFL.txt`). Before using a character outside Latin-1 or common punctuation, check that the subset includes it. Newsreader has no true small caps or old-style numerals, so `.sc` builds small caps from capitals (set the size and weight where you use it), and numerals are always lining.
- `images/`: figures (640px-wide WebP), the headshot (`profile_photo.webp` for the page, `profile_photo.jpg` for structured data), `og-card.png` (the link-preview image), and the Apple touch icon.
- `assets/Danny_Collinson-resume.pdf`: the résumé linked from the sidebar.
- `assets/bayesian-modeling-of-caulobacter-growth-times.html`: the notebook linked from the *Caulobacter* project.
- `assets/openpgp-danny_at_dannycollinson_com-…-public.asc`: the public PGP key linked from the About section, next to its fingerprint. If you replace the key, update the link and the fingerprint together.
- `404.html`: the page GitHub Pages shows for missing URLs. It is served at any path, so its links and fonts use root-relative URLs (`/fonts/...`).
- `tools/og-card.html`: source for `images/og-card.png`. The command to re-render it is in a comment at the top of the file.
- `favicon.ico`, `CNAME`: the favicon and the custom domain.
- `.well-known/openpgpkey/`: Web Key Directory (WKD), so email apps and GnuPG can find the PGP key from the address alone (`gpg --locate-keys danny@dannycollinson.com`). It uses the direct method, with no `openpgpkey.` subdomain. `hu/57f91moszq5u15no4a59pp7pujgeaj4c` is the key in binary form, named for the hash of `danny` (`gpg-wks-client --print-wkd-hash danny@dannycollinson.com`). `policy` must exist, even empty. To replace the key, run `gpg --dearmor < new-key.asc > .well-known/openpgpkey/hu/57f91moszq5u15no4a59pp7pujgeaj4c`.
- `.nojekyll`: turns off GitHub Pages' Jekyll step, which would otherwise skip the `.well-known` folder. The site doesn't use Jekyll.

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

  Then copy an existing `<figure class="fig">` block and renumber the figure captions that follow it. Photos are cropped to 4:3; add the class `whole` to show a chart or diagram uncropped, and wrap it in a link to the image (`<a href="images/x.webp"><img …></a>`). Linked figures open in a viewer on the page, which Esc, a click or the × button closes. Without JavaScript the link opens the image file. Add `bright` to dim white-background images in the dark theme.
- **References** are numbered in order of first citation. Cite one with `<a class="cite" id="cite-N-k" href="#ref-N">[N]</a>`, where `k` counts the citations of reference N in page order. Each reference's number links back to `#cite-N-1`; the script changes that to the citation the reader last followed. Adding a reference in the middle means renumbering the list and every citation after it. Mark your own name with `<span class="me">`. Entries follow IEEE style (quoted titles, italic venues, `vol.`/`no.`/`pp.`, abbreviated months, DOIs), with one deliberate exception: works with more than six authors that you co-authored list every author, so your name shows, instead of “First Author *et al.*”
- **Title block or abstract changes:** update `tools/og-card.html` to match and re-render `images/og-card.png`.
- **Print:** the `@media print` rules at the end of the stylesheet turn the page into a plain résumé. Check them after layout changes.

## Deployment

GitHub Pages publishes the root of the `trunk` branch to dannycollinson.com. Anything merged into `trunk` goes live.
