# surinderpalsingh.com

Personal site of Surinderpal Singh, mortgage broker with The Mortgage Centre - Elevo Mortgages in Calgary (office: Gold Lion Mortgages Inc.).

- Plain static HTML, hosted on GitHub Pages
- Custom domain set in `CNAME`; DNS at Porkbun
- Edit `index.html` and push to `main` to update the live site

## Old page redirects

The `*.html` files other than `index.html` and `404.html` redirect old Mortgage Centre addresses (for example `/contact-us`, `/mortgage-calculators`) to the matching section of this site or to goldlionmortgages.com, so old Google links keep working. Anything else lands on `404.html`, which sends visitors home.

Redirect stubs must NOT carry `<meta name="robots" content="noindex">`. Google treats the instant meta refresh as a permanent redirect only if it can process the page; a `noindex` makes it drop the old URL instead of passing its ranking to the new one. Point stubs at goldlionmortgages.com clean URLs (no `.html`) so the canonical matches the target page's own canonical.

## RECA advertising rules this site follows

- The brokerage name, exactly as licensed ("The Mortgage Centre - Elevo Mortgages"), appears on every page, including the 404 page and redirect stubs. Never abbreviate it.
- The brokerage name is always more prominent than "Gold Lion Mortgages Inc.", which is described only as the office, never as the brokerage. No Gold Lion logo.
- No guarantees, no "best rate" or "#1" claims, no rates without full cost-of-credit disclosure. Every number (60+ lenders, Google reviews) must be verifiable; update the review count and the "current as of" date in the footer when they change.
- Licensed in Alberta only; say so.
- Fonts are self-hosted in `/fonts` (SIL OFL), so the site makes no third-party requests and the footer privacy note stays true.
