# Portfolio preview

Review environment for [dg-portfolio](https://github.com/dgutensohn03/dg-portfolio). The original repository remains the source of truth. This builds the `portfolio/professional-positioning` branch and publishes separately. Production is not modified.

## Enable once

In Settings → Pages, choose **GitHub Actions** as Source. Then open Actions → Build and deploy portfolio preview → Run workflow. Manual runs fetch the latest source branch; commits to this repository also trigger a refresh.

Preview: https://dgutensohn03.github.io/dg-portfolio-preview/

The preview is public, with noindex metadata. It is not a private or authenticated environment.

## Current preview revision

- Homepage and About redesign.
- LRS Analytics and AI-assisted lifecycle use the existing ProjectCard template, with thumbnails and case study links.
- Source revision: `9d37d59d25e6bb588a649c7ccadca05c81ec45ab` (development branch, not production).
