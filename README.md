# hungnguyen167.github.io

Source for the academic website of **Dr. Hung H. V. Nguyen**, Postdoctoral Researcher at the Deutsches Institut für Erwachsenenbildung (DIE).

🌐 **Live site:** <https://hungnguyen167.github.io>

## What's here

| Content | Edit in |
| --- | --- |
| Introduction (homepage) | `_pages/about.md` |
| Publications and working papers | `_bibliography/papers.bib` |
| CV | `_data/cv.yml` |
| Research projects | `_data/projects.yml` |
| Software repositories | `_data/repositories.yml` |
| News items | `_news/` |

## Deployment

Pushing to `main` triggers the **Deploy site** GitHub Action (`.github/workflows/deploy.yml`), which builds the site with Jekyll and publishes it to the `gh-pages` branch. Changes usually go live within a few minutes.

## Local preview

Requires [Docker](https://docs.docker.com/get-docker/):

```bash
docker compose pull
docker compose up
```

Then open <http://localhost:8080>.

## Credits

Built on the [al-folio](https://github.com/alshedivat/al-folio) Jekyll theme (MIT License; see `LICENSE`). Theme documentation: `INSTALL.md`, `CUSTOMIZE.md`, `FAQ.md`.
