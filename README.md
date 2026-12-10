# swissinnovationstudios.github.io

Organization root site for Swiss Innovation Studios on GitHub Pages. It is the studio's portfolio: every app gets its own section with screenshots, a short pitch, platforms and links (website, stores, play in the browser), followed by a short "about" section.

- German at `/` (`index.html`), English at `/en/` (`en/index.html`). Both pages share `css/site.css` and link to each other with `hreflang`. Change content in both languages together.
- Static HTML and CSS: no build step, no JavaScript, no cookies, nothing loaded from third-party servers. Typefaces (Fraunces, Instrument Sans) are self-hosted in `fonts/` under the SIL Open Font License (`fonts/OFL-*.txt`).
- Images live in `img/` as AVIF and WebP in two widths, copied from the app sources and resized for the web. `img/og-image.jpg` / `og-image-en.jpg` are the link previews.
- To preview locally, run `python -m http.server 8000` in this folder and open `http://localhost:8000/`.

The site also serves the files that Google services look for at the domain root: `app-ads.txt` (AdMob, all Teide apps), the AdSense ownership tag (`google-adsense-account` in `index.html`) and `ads.txt` for the web games.

## Google Search Console

The whole organization (this page and every app below it) is one URL-prefix property `https://swissinnovationstudios.github.io/` in Google Search Console. A Domain property is not possible: the DNS zone of `github.io` belongs to GitHub. Ownership is verified by `googlef8b821adee809ea5.html`.

- `robots.txt` blocks nothing and only points to the sitemap. It is the only `robots.txt` that counts for all apps: crawlers ignore one in a sub-path such as `/teide-game/robots.txt`.
- `sitemap.xml` lists the public pages: both language versions of this page and the public pages of all apps. **New app or new page = add it here**, and give it a section on both language versions of this page.
- To keep a page out of search, put `<meta name="robots" content="noindex">` into that page (in the app's own repo) and leave it out of the sitemap. Do not block it in `robots.txt` as well, or Google never sees the `noindex`. Both web games (`/teide-game/`, `/lilyword-game/`) and the Prioritisation Assistant are kept out of search this way; this page may still link to them.

Details: Lilyword roadmap, item WEB-6.

**WARNING:** Never delete or rename `app-ads.txt`, `ads.txt` or `googlef8b821adee809ea5.html`, and keep the `google-adsense-account` meta tag. If AdMob or AdSense can no longer find them, ad serving for the apps or the web game gets limited; without the verification file the Search Console property loses its owner.
