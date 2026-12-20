# GitCore Pages

This repository contains only website files that users explicitly publish from GitCore, plus the GitHub Actions workflow that deploys them.

## Published site layout

Each website is stored under:

`sites/<username>/<repository>/`

Its public URL is:

`https://niklas-h1y.github.io/Gitcore-Pages/sites/<username>/<repository>/`

GitCore copies the selected repository root or `/docs` folder into that path. Republish replaces only that website's files; unpublish removes only that website's files.

## Deployment

The `.github/workflows/deploy-pages.yml` workflow is started by GitCore through `workflow_dispatch`. It publishes the `sites/` directory using GitHub Pages.

In repository Settings → Pages, use **GitHub Actions** as the build and deployment source if it is not already configured.

## Trust boundary

This repository does not contain GitCore credentials, private storage, user registry data, or application code. Published website files are public and may contain arbitrary user JavaScript. The deployment workflow has read-only access to this repository's contents and Pages deployment permissions; it has no access to GitCore or Github-Storage.

Only GitCore repositories marked public are eligible for publishing. GitCore performs best-effort checks for common secret filenames, common token/private-key patterns in text files, and symlink entries before copying; these checks cannot guarantee that content is safe or secret-free. GitHub Pages project sites share the `niklas-h1y.github.io` browser origin. Different URL paths are not a browser security boundary. Configure a separate custom hostname for this Pages project before hosting untrusted JavaScript, and do not store secrets in published site code.
