# MadamWeb architecture

The standalone seller-services site is served by GitHub Pages. The browser loads `index.html` and its supporting assets from the same published site.

## Components

| Component | Source | Responsibility |
| --- | --- | --- |
| Site | `index.html`, `assets/` | Public copy, layout and supporting media. |
| Publication | `.github/workflows/pages.yml` | Packages the checked-out site and publishes it on changes to `main`. |
| Domain | `CNAME` | Custom hostname configuration. |

## Maintenance

The Pages workflow uploads the repository directory. Keep customer briefs, order details and deployment credentials outside the published tree.
