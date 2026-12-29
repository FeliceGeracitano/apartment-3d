# Deployment

[← Back to README](../README.md)

The site is hosted on [AWS Amplify Hosting](https://aws.amazon.com/amplify/hosting/).

**Live site:** <https://main.d3mvmcyhyd8urf.amplifyapp.com>

## How it works

Every push to the `main` branch starts a new build and publishes it to the live site.

Amplify reads `amplify.yml` from the repository, so no build settings need changing in the console:

1. `sudo dnf install -y libatomic` adds a system library that the Linux binaries of Node 26 need.
2. `nvm install` and `nvm use` select the Node.js version from `.nvmrc` (Node 26 LTS).
3. `npm ci --cache .npm --prefer-offline` installs dependencies from `package-lock.json`.
4. `npm run build` creates the production build.
5. The `dist/` folder is published.

The `.npm/` cache directory is persisted between builds. The Amplify build image must be **Amazon Linux 2023** (App settings → Build settings → Build image settings), which ships the glibc version required by Node 26 and the `dnf` package manager.

## Setting it up from scratch

1. In Amplify Hosting, create a new app and connect this repository.
2. Choose the branch to publish (`main`).
3. Keep the detected build settings: Amplify picks up `amplify.yml` on its own.

## Notes

- The build uses relative paths (`base: './'` in `vite.config.js`), so it also works from a subfolder or a
  custom domain.
- To check a build before pushing, run `npm run build` and `npm run preview` locally
  (see [Development](development.md)).
