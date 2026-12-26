# Notes

My personal notes, published at <https://hassan.umari.dev/notes/>. Built with [Docusaurus 2](https://docusaurus.io/).

```bash
yarn          # install
yarn start    # local preview with live reload
yarn build    # production build, also checks for broken links
```

Every push to `main` builds and deploys the site to GitHub Pages ([workflow](.github/workflows/deploy.yml)).

## Adding notes

Notes are Markdown files in `docs/`. The sidebar follows the folders. Number prefixes (`01-`, `02-`) set the order and do not appear in the URLs.
