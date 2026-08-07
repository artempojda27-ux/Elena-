# Hotel Elena — concept website

Single-page concept for Hotel Elena, Golden Sands (Bulgaria).

- `index.html` — 190 KB, all photography lives in `/img` and loads lazily
- 5 languages (EN / BG / RU / RO / DE), auto-selected from the browser
- Booking request sheet (e-mail + copy fallback + phone)
- schema.org Hotel + FAQPage markup, cookie consent, link preview card

## Deploy on Vercel
1. Push this folder to GitHub
2. vercel.com → Add New Project → import the repo
3. Framework: **Other**, no build command → Deploy

Or: `npx vercel --prod`

## After connecting a real domain
Replace `elenahotel.vercel.app` in these places with the hotel's domain:
- `og:image` and `twitter:image` in `index.html`
- `robots.txt` and `sitemap.xml`

## Analytics
`index.html` contains a GA4 placeholder (`G-XXXXXXXXXX`) that only loads
after the visitor accepts cookies. Replace it with the hotel's own ID.
