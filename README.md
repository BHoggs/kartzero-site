# kartzero-site

The marketing site for KartZero, served by GitHub Pages at
https://kartzero.hoggi.nz/ (custom domain set by the `CNAME` file).

It is plain static HTML and CSS with no build step: `index.html`,
`assets/style.css` and the screenshots in `assets/img/` (copied from the
operator manual in the main KartZero repository). GitHub Pages builds it with
Jekyll, and `_config.yml` keeps repo-only files such as this README off the
published site.

## Preview

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Publish

Pages deploys from the `main` branch, root folder. Push to `main` and the site
updates within a minute or two.
