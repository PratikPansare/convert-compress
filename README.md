# Convert & Compress – website

One static page (`index.html`, no build step) plus images. The scroll-driven 3D compressor scene
(`#journey`) uses Three.js 0.160 from the jsDelivr CDN; if WebGL or the CDN is unavailable, or the visitor
prefers reduced motion, the section falls back to plain cards. Preview locally:

    python -m http.server 8765 --directory website

## Hosting (GitHub Pages, free)
Live address: **https://pratikpansare.github.io/convert-compress/** – GitHub project site from the
`PratikPansare/convert-compress` repository (main branch, root folder). Kept as a project site so a future
user site / custom-domain portfolio doesn't collide with it. Note: crawlers only read robots.txt at the
domain root, so submit sitemap.xml directly in Google Search Console.
Upload the contents of this folder (index.html, favicon-32.png, apple-touch-icon.png, robots.txt, sitemap.xml, .nojekyll, img/).

If you use a different address (custom domain or another repo), replace `https://pratikpansare.github.io/convert-compress/`
in `index.html` (canonical, og:url, og:image, JSON-LD), `sitemap.xml` and `robots.txt`.

## After it's live (for Google)
1. Google Search Console → add the site → verify (HTML-tag method: paste the meta tag into `<head>`).
2. Submit `sitemap.xml` and request indexing of the home page.
3. Link to the site from the Microsoft Store listing ("Website" under Properties → Support info) and
   anywhere you post about the app – links from other sites are what move it up in Google.

## Store link tracking
Every button links to the Store with a `cid` (campaign id): `website-nav`, `website-hero`, `website-free`,
`website-pro`, `website-footer`. Partner Center → Analytics → Acquisitions shows installs per campaign.
