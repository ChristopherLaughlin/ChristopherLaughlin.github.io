# ChristopherLaughlin.github.io

Profile site for Christopher Laughlin: a single landing page linking to the projects [xtraclean](https://christopherlaughlin.github.io/xtraclean/) and [statement-sieve](https://christopherlaughlin.github.io/statement-sieve/).

Live site: https://christopherlaughlin.github.io/

## Structure

- `index.html`: the whole site, a single static page with inline CSS and no build step.
- `.nojekyll`: tells GitHub Pages to serve files as-is, without Jekyll processing.
- Served by GitHub Pages from the default branch.

## Preview locally

Open `index.html` in a browser, or serve the folder with a simple static server:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000/
```

Note: the project links (`/xtraclean/`, `/statement-sieve/`) are root-relative and are served by their own repos, so they only resolve on the live site.
