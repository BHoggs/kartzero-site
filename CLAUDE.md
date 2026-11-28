# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

The one-page product site for KartZero, timing software for rental kart tracks. It's plain static HTML and CSS with no build step, framework, linter or tests. GitHub Pages serves it from the `main` branch root at https://kartzero.hoggi.nz/ (set by the `CNAME` file). Pages builds with Jekyll, which copies `index.html` and `assets/` unchanged because they have no front matter. `_config.yml` excludes `CLAUDE.md` and `README.md` from publishing. **Any other file committed at the root is public**, so add repo-only files to that `exclude` list. Don't add front matter (`---` blocks) to the HTML, or Jekyll will start processing it.

KartZero itself lives in the sibling repo `../kart-timing`. Its operator manual (`docs/manual/src/`) is the source of truth for anything the site says about features, and its screenshots live in `docs/manual/src/images/{user,admin}/`.

## Preview and publish

```sh
python3 -m http.server 8000   # or the "site" config in .claude/launch.json
```

- Pushing to `main` publishes straight to the live site. Make changes locally, show the user the preview at desktop (1440px) and phone (375px) widths, and **commit and push only when the user says so**.
- Check for a page that scrolls sideways (`document.documentElement.scrollWidth > innerWidth`) and for broken images.
- After pushing, the build status is at `gh api repos/BHoggs/kartzero-site/pages/builds/latest`. GitHub rebuilds in about a minute.
- The user sometimes edits the repo on GitHub (they added `CNAME` that way), so fetch and rebase if a push is rejected.

## Page structure

Everything is in `index.html` and `assets/style.css`. Sections, in order:
1. hero (headline, lead, screenshot with no caption)
2. `#about` "Why KartZero?" (the personal statement)
3. `#features`
4. `#architecture`
5. `#ecosystem`
6. `#coming-soon`
7. `#beta` (the only mention of the private beta)

- **Feature rows:** each feature is an `<article class="feature">` holding a `.copy` block (an `h3`, one sentence, 3–4 bullets) and either one `<figure class="fig">` or a `.shot-stack` of several. Rows alternate image sides automatically through `.feature:nth-of-type(even)`, so new rows need no extra classes.
- **Screenshots:** each one is `<figure class="fig"><a class="shot frame" href="assets/img/X.png"><img …></a><figcaption>…</figcaption></figure>`.
  - The inline script at the bottom turns every `a.shot` into a `<dialog>` lightbox. Without JS, the link opens the full image.
  - Give `<img>` the image's real pixel `width`/`height`, a descriptive `alt`, and `loading="lazy"` (except the hero).
- **Paths:** all relative, so the site also works under a sub-path.
- **Styling:** colours are CSS variables on `:root`. The theme is dark only, and the accent `#e94560` matches the KartZero app.

## Screenshots

- Copy screenshots from `../kart-timing/docs/manual/src/images/` into `assets/img/`. Look at each one before using it.
- Some still show the old product name "TimingKit": `user/karts.png` in its footer, `user/print-report.png` in its header. Don't use those. The one exception is `print-report.png`, which the user said to use until they replace it.
- Delete an image from `assets/img/` once the page stops using it.

## Writing style

The site is a humble product outline written by the person who built KartZero. It isn't a sales page. Keep to the voice already on the page.

- **Plain and brief:** say what the feature does in ordinary words. A section is a heading, one sentence and a few short bullets. No walls of text.
- **No AI-isms:** no "No X, no Y, just Z", no "Say goodbye to…", no "seamless", "effortless", "powerful", "unlock", "supercharge" or "game-changer", no hype or exclamation marks. Don't stack triplets for rhythm.
- **Humble, first person where it's personal:** for example, "If you're interested in helping me test and develop it, please get in touch". The "Why KartZero?" section is the user's own reasoning and joke. Keep it, and don't sign it with their name.
- **Non-technical:** no languages, frameworks or libraries (Go, Svelte, TypeScript, SQLite and so on), and no explanations of internals such as concurrency or queues. Naming REST, WebSocket and MQTT as ways to connect is fine. Describe what the user notices ("timing keeps running"), not how it works.
- **"Open" means the ecosystem only:** KartZero isn't open source (yet). Use "open" only in "open ecosystem", never about the software itself.
- **Free:** you may say KartZero is free. Don't make pricing or licensing claims beyond that.
- **Private beta:** mention it once, at the bottom, with brett@hoggi.nz as a plain mailto link. No badges, pills or call-to-action buttons.
- **Accurate:** check every feature claim against the manual in `../kart-timing/docs/manual/src/`. Coming-soon items are only the ones the user has named: cloud results, and live timing on customers' phones.
- **Captions:** a short phrase saying what the screenshot shows.
