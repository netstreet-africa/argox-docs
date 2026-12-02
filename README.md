# ArgoX docs

The documentation site for ArgoX (Pty) Ltd: the four products we build and run, the five services we deliver, and the release notes for both. Built with [Mintlify](https://mintlify.com).

Live site: **[docs.argox.africa](https://docs.argox.africa)**

## Run it locally

```bash
npx mint@latest dev
```

Then open http://localhost:3000. The preview reloads as you save.

Before you commit:

```bash
npx mint@latest validate       # fails on errors, prints warnings too
npx mint@latest broken-links   # checks internal links
```

## What is where

| Path | What it holds |
| --- | --- |
| `docs.json` | Site config: theme, brand colours, fonts, navigation, navbar and footer |
| `index.mdx` | The home page |
| `get-started/` | How we work, and support |
| `products/` | Waitron, Hovio, Movilo and Sentrix |
| `services/` | Software development, automation, AI, data and analytics, cloud migration |
| `release-notes/` | Product releases, and website and docs releases |
| `logo/`, `favicon.svg` | The ArgoX wordmark (ink and white) and the app icon |
| `images/products/` | The real product screens, taken from the website |

Pages are MDX. The path is the URL: `products/waitron.mdx` serves at `/products/waitron`. A page that is not listed in `docs.json` does not appear in the sidebar.

## Writing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the house style and the release-note format. The short version: South African English, plain short sentences, sentence case headings, and never describe a feature that does not exist yet.

## Brand

Colours, type and the rest come from the ArgoX Brand Manual. The values used here:

| | |
| --- | --- |
| ArgoX Blue | `#0D46DB` |
| Blue Hover | `#0B3DB0` |
| On-blue Accent (dark mode) | `#9FC2FF` |
| Type | IBM Plex Sans, weights 400, 500 and 600 |

The logo files are copied from the website and are final. Don't redraw or restyle them.

Pages are composed in bands, as the manual sets out: the Navy strip above the header, ArgoX Blue
hero and closing bands with the slow wave lines behind them, light sections between, and the
Footer Blue footer carrying the lockup with "A Netstreet company". The band classes live in
`style.css`; see [CONTRIBUTING.md](CONTRIBUTING.md) for how to use them.

## Publishing

A push to `main` deploys the site. The repository is connected to the Mintlify deployment
`argo-x`, with `main` as the deploy branch and no content directory, so everything at the
root of this repository is published.

| | |
| --- | --- |
| Custom domain | [docs.argox.africa](https://docs.argox.africa) |
| Mintlify domain | [argo-x.mintlify.app](https://argo-x.mintlify.app) |
| Deploy branch | `main` |

A commit with no file changes is skipped, so an empty commit will not force a redeploy.

---

ArgoX (Pty) Ltd, registration number 2026/964484/07. A Netstreet company.
