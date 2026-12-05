# Portfolio preview

Review environment for [dg-portfolio](https://github.com/dgutensohn03/dg-portfolio). The original repository remains the source of truth. This builds the `portfolio/professional-positioning` branch and publishes separately. Production is not modified.

## Enable once

In Settings → Pages, choose **GitHub Actions** as Source. Then open Actions → Build and deploy portfolio preview → Run workflow. Manual runs fetch the latest source branch; commits to this repository also trigger a refresh.

Preview: https://dgutensohn03.github.io/dg-portfolio-preview/

The preview is public, with noindex metadata. It is not a private or authenticated environment.

## Current preview revision

- Simplified editorial links, consistent fact typography, and quieter About and project cards.
- Enterprise workforce context, with global clients replacing the developer headcount in the homepage facts.
- Source revision: `b8d8d870e8e4301909675a0bea32116c09b8d7b1` (development branch, not production).
