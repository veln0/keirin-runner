# keirin-runner

Scheduled publisher for the BANK keirin static site.

Every 15 minutes (JST daytime window) this repository checks out [`veln0/keirin`](https://github.com/veln0/keirin), runs `publish.py`, and deploys the generated static files to **GitHub Pages**.

- Live site: https://veln0.github.io/keirin-runner/
- Workflow: [`.github/workflows/update.yml`](.github/workflows/update.yml)

### One-time setup

In the repository **Settings → Pages**, set **Source** to **GitHub Actions** (if not already enabled). Deployments use the `github-pages` environment created by the workflow.
