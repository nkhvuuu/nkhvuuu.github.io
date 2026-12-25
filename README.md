# dodendi website

Published copy of the dodendi shop site, served at https://dodendi.com (GitHub Pages, custom domain set by the `CNAME` file; https://nkhvuuu.github.io redirects there).

- `index.html`: the shop page. Styles and code are in this one file; edit it directly.
- `assets/`: the wordmark, lace and damask, the fonts (same files as Google Fonts, all under the SIL Open Font License), the QR code library (qrcode-generator 1.4.4, MIT) and `share.jpg`, the picture shown when the link is shared.
- `admin.html`: the shop admin at /admin.html (sign-in for the owner and helpers).
- `robots.txt`, `sitemap.xml`: for search engines.

Products, photos and Instagram posts live in Supabase and are edited in the admin. They are not copied into `index.html`: when the database can't be reached, a first-time visitor sees a short note with "Try again" and an Instagram link. The old built-in list of 47 pieces is in the git history (commit 467386c). The admin's one-time "import" button read that list, so it now has nothing to import.
