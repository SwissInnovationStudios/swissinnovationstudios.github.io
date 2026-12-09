# swissinnovationstudios.github.io

Organization root site for Swiss Innovation Studios on GitHub Pages. For now it only serves a minimal placeholder `index.html` (links to Teide and Lilyword) and the `app-ads.txt` that AdMob crawls for both Teide apps (Android and iOS).

It also carries the AdSense ownership tag (`google-adsense-account` in `index.html`) and `ads.txt` for the web game Lilyword (`/lilyword-game/`); AdSense reads both from the domain root, like AdMob reads `app-ads.txt`.

## Google Search Console

The whole organization (this page and every app below it) is one URL-prefix property `https://swissinnovationstudios.github.io/` in Google Search Console. A Domain property is not possible: the DNS zone of `github.io` belongs to GitHub. Ownership is verified by `googlef8b821adee809ea5.html`.

- `robots.txt` blocks nothing and only points to the sitemap. It is the only `robots.txt` that counts for all apps: crawlers ignore one in a sub-path such as `/teide-game/robots.txt`.
- `sitemap.xml` lists the public pages of all apps. **New app or new page = add it here**, like the link on `index.html`.
- To keep a page out of search, put `<meta name="robots" content="noindex">` into that page (in the app's own repo) and leave it out of the sitemap. Do not block it in `robots.txt` as well, or Google never sees the `noindex`. Both web games (`/teide-game/`, `/lilyword-game/`) are kept out of search this way; the entry points are the app websites.

Details: Lilyword roadmap, item WEB-6.

**WARNING:** Never delete or rename `app-ads.txt`, `ads.txt` or `googlef8b821adee809ea5.html`, and keep the `google-adsense-account` meta tag. If AdMob or AdSense can no longer find them, ad serving for the apps or the web game gets limited; without the verification file the Search Console property loses its owner.
