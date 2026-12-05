# CapPops public site

Static pages for https://captionpop.app, hosted from this repository. All source is UTF-8; there is no build step or third-party frontend dependency.

## Current review

The site uses background #17221A, cards #212F25, raised surfaces #314636 and outlines #526556. Text accents use #FF517F, and primary buttons use a 45-degree gradient from #C327BB to #FF517F. The v12 mark and matching 512px app icon are in assets/.

Home describes the public Android release. Pricing text uses Google Play local pricing.

For a local preview, run `python -m http.server 8080 --bind 127.0.0.1` from this directory. Open http://127.0.0.1:8080/.

Before publishing, review all five pages at narrow/mobile and desktop widths, check local links/assets, keyboard navigation and UTF-8. Keep privacy, terms, support and deletion URLs unchanged. Review content changes before merging to the publishing branch.
