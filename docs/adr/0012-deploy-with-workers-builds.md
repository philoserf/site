# Deploy the static site with Workers Builds

Cloudflare builds each branch and publishes main. The Worker serves Hugo's `public/`, including its 404 page. A branch gets a version upload and a build result, with no preview address.

This replaces [ADR 0002](0002-publish-to-github-pages.md). The deploy I run at home and the one Cloudflare runs both take their build from `wrangler.jsonc`. That build has to fetch the history a shallow checkout leaves behind or Hugo dates every essay to the same commit. The GitHub connection and choice of Hugo version still live in Cloudflare's dashboard.

## Considered Options

- **Keep GitHub Pages.** The workflow showed the build and deploy together. A local build stopped short of the handoff to Pages.
- **Deploy by hand.** The same command works from my Mac, but merging a publisher's pull request would leave the site waiting for me.
