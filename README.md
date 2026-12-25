# Ahmed F. Wahballah (Sheekovic)

[My portfolio](https://sheekovic.github.io/) features ja4ke, Proteus Browser, QuiverDL and VibeRa Studio. The homepage is static HTML with a dedicated stylesheet, local fonts, a downloadable CV and structured data. Existing browser utilities remain available under [Tools](https://sheekovic.github.io/tools.html).

Edit the portfolio in `src/pages/index.html` and `src/styles/portfolio.css`. Keep project links and descriptions in sync with the JSON-LD graph. Fonts and their licenses, project logos, artwork, social preview and CV are in `public/portfolio/`.

## Project structure

```text
src/
  pages/          Source HTML pages
  js/             Shared scripts and page logic
    tools/        Tool-specific JavaScript
  styles/         Shared and page-specific CSS
    tools/        Tool-specific styles
public/           Images, feeds, verification files, and downloadable assets
scripts/          Build and validation scripts
dist/             Generated deployment artifact (not committed)
```

## Local development

Node.js 22 or newer is required.

```bash
npm ci
npm run check
```

`npm run check` scans for blocked credential patterns, validates JavaScript, tests the YouTube counter client, builds the site, and checks local links and assets.

To build without the other checks:

```bash
npm run build
```

Serve `dist/` with any local static server. Do not open source HTML files directly because root-relative assets and ES modules expect an HTTP origin.

## Configuration and deployment

Pushes to `main` build `dist/` and deploy it through GitHub Actions. Browser-visible Firebase configuration is rendered only into the deployment artifact from GitHub repository secrets. See [SECRETS_SETUP.md](SECRETS_SETUP.md) for the required names and rotation workflow.

Never commit credentials, private keys, session data, or generated local secret reports. Run `npm run check:secrets` before pushing.

## Contributing

This is primarily a personal learning repository, but focused fixes and improvements are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md), keep changes small, and include `npm run check` results in the pull request.

## Security and license

Report vulnerabilities privately using the process in [SECURITY.md](SECURITY.md). Do not open a public issue for a suspected vulnerability or exposed credential.

Original project code is available under the [MIT License](LICENSE). Third-party components retain their own licenses; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Author

Ahmed F. Wahballah — [GitHub](https://github.com/Sheekovic)
