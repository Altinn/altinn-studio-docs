# Altinn Studio docs

![Build and Deploy](https://github.com/Altinn/altinn-studio-docs/actions/workflows/hugo.yml/badge.svg)

This repo contains the source for the [Altinn 3 documentation](https://docs.altinn.studio/).

There are two ways to edit and test your changes to the docs:

## Running Hugo locally

> See [CONTRIBUTING](./CONTRIBUTING.md) for even more details.

1. Install the required software ([Git](https://git-scm.com/downloads), [Hugo](https://gohugo.io/installation/), [Node.js](https://nodejs.org/) and [Visual Studio Code](https://code.visualstudio.com/))
2. Clone the repo
   ```shell
   git clone https://github.com/altinn/altinn-studio-docs
   ```
3. Navigate to repo folder, install the npm dependencies (Designsystemet) and run Hugo
   ```shell
   npm ci
   hugo server --navigateToChanged
   ```
   Search does not work with `hugo server` alone, because the search index ([Pagefind](https://pagefind.app/)) is built in a separate step. To test search locally, build the site to `public/` and generate the index:
   ```shell
   hugo
   npx -y pagefind --site "public"
   ```
   `hugo server` then serves the index from `public/pagefind/`. The index is a snapshot, so run both commands again to include new or changed pages.
4. The documentation can now be opened in browser at http://localhost:1313/
5. Edit and save files to get the site refreshed in your browser, so you can test your changes
6. When happy, [push your changes](https://github.com/Altinn/altinn-studio-docs/blob/master/CONTRIBUTING.md#push-your-changes-to-github)
