# autonot

Short for "automate or not", this web app is:

- A calculator based on [xkcd #1205](https://xkcd.com/1205/)
- An excuse to learn some SvelteKit, Tailwind, and Cloudflare Workers

The source code here is [MIT licensed](./LICENSE.md). The xkcd web comic is a work by Randall Monroe
under a [Creative Commons Attribution-NonCommercial 2.5 License](https://xkcd.com/license.html). The
favicon is from [Twemoji](https://twemoji.twitter.com/) by Twitter under a [Creative Commons
Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).

## Prerequisites

- Node.js (see `.nvmrc` and `package.json#engines` for version)
- npm

## Local Development

```bash
npm install
npm run dev
```

## Quality Checks

```bash
npm run lint
npm run check
npm run build
```

## Deployment (Cloudflare Workers)

This app uses the SvelteKit Cloudflare adapter (`@sveltejs/adapter-cloudflare`) configured for
static-assets-only deployment on Cloudflare Workers via [`wrangler.toml`](./wrangler.toml).

Cloudflare Workers Builds should build with standard npm install/build steps (`npm run build`)
and deploy with `npx wrangler deploy`, without requiring `--force`/`--legacy-peer-deps`.
