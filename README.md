# SoloBots documentation

Source of the SoloBots documentation site, published at
<https://solobots.github.io/solo-docs/>. It is built with
[Zensical](https://zensical.org).

## Working on the docs

```sh
uv sync                 # install Zensical
uv run zensical serve   # live preview on http://localhost:8000
uv run zensical build   # build the static site into site/
```

Pages live in `docs/`, navigation and theme settings in `zensical.toml`.
Every push to `main` is deployed to GitHub Pages.
