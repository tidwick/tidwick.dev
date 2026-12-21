# tidwick.dev

[![Workers Builds](https://img.shields.io/github/check-runs/tidwick/tidwick.dev/main?nameFilter=Workers%20Builds%3A%20tidwick-site&label=Workers%20Builds)](https://github.com/tidwick/tidwick.dev/commits/main)

Static site for [tidwick](https://github.com/tidwick/tidwick), built with Astro.

    npm install
    just check      # astro check + build into dist/
    just preview    # build, then serve for two minutes

`dist/` is served as Workers static assets (`wrangler.jsonc`). Brand files
(`hero.svg`, `avatar.svg`) are for the README and the org profile; the site
serves only `public/`.

## Deploys

Cloudflare Workers Builds deploys `main` to [tidwick.dev](https://tidwick.dev/); a pull request
gets a Preview URL. GitHub Actions only tests (`just ci`), and no workflow holds a Cloudflare
credential. If Workers Builds is down, a maintainer runs `npm run build`, then `npx wrangler deploy`.
The site deploys from `main`; the app repository has the `next`/`main` release flow.
