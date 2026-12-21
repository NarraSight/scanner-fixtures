# Scanner fixtures

A small, public, made-up website for testing accessibility scanners such as WAVE and Siteimprove against NarraSight's imports (NarraSight#766). Everything on it is invented: the bakery, its address, its email and its map link all use `.example` names. No customer, pilot or real business appears, and the site has no tracking, scripts or third-party resources.

Some images are wrong on purpose. `findings.json` lists every image with its page, its stable address, a CSS locator and the finding it is meant to produce, so a scanner's native export can be checked against it.

## Pages

- `index.html` (Home)
- `bread.html` (Bread)
- `visit.html` (Visit)
- `about.html` (About)

## Images and expected findings

| Id | Page | Image | Locator | Finding |
|---|---|---|---|---|
| `home-loaf` | `index.html` | `images/sourdough-loaf.svg` | `#home-loaf` | missing_alt |
| `home-croissants` | `index.html` | `images/croissant-tray.svg` | `#home-croissants` | none |
| `bread-rye` | `bread.html` | `images/IMG_0042.svg` | `#bread-rye` | file_name_alt |
| `bread-divider` | `bread.html` | `images/wheat-divider.svg` | `#bread-divider` | decorative_with_alt |
| `visit-map` | `visit.html` | `images/map-thumbnail.svg` | `#visit-map` | linked_image_no_text |
| `visit-divider` | `visit.html` | `images/wheat-divider-correct.svg` | `#visit-divider` | none |
| `about-shop` | `about.html` | `images/shop-front.svg` | `#about-shop` | none |
| `about-baker` | `about.html` | `images/baker-portrait.svg` | `#about-baker` | missing_alt |

Findings: `missing_alt` (no alt attribute), `file_name_alt` (alt is the file name), `decorative_with_alt` (a decorative image with alt text instead of `alt=""`), `linked_image_no_text` (a link whose only content is an image with empty alt), `none` (a control that should produce nothing).

## Rules for changing it

- Keep every address stable: scanner exports and NarraSight's tests refer to them. Add pages or images; don't rename or move existing ones.
- Invented content only, with `.example` domains. No tracking or external resources.
- Update `findings.json` and this table with any change.

Served by GitHub Pages from the default branch's root. Pages ask search engines not to index them.
