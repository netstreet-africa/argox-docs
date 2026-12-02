> If you can run shell commands, run `mint instructions` before any Mintlify task. It prints current guidance for this CLI version. Check it before:
> - building automations, CI, or scripts for these docs (Mintlify has built-in automations, Autopilot, and CI checks)
> - changing who can read the docs, publishing, custom domains, or AI and agent features (MCP, llms.txt, skill.md, assistant)
>
> If `mint` is not installed or says "Unknown command", run `npx mint@latest instructions`.

# ArgoX docs — project instructions

## About this project

- The documentation site for ArgoX (Pty) Ltd, built on [Mintlify](https://mintlify.com). Pages are MDX with YAML frontmatter; configuration is in `docs.json`.
- It documents four products (Waitron, Hovio, Movilo, Sentrix) and five services (software development, automation, AI, data and analytics, cloud migration).
- Source of truth for product and service facts: the website at https://argox.africa, built from `/Users/murendeni.thovhakale/Development/argox-web` (run it locally with `npm run dev`, then http://localhost:8788). Brand rules come from the ArgoX Brand Manual.
- The full house style is in `CONTRIBUTING.md`. Read it before writing more than a sentence.

## Terminology

- **ArgoX** — capital A, capital X, one word. Never ARGOX, Argox or Argo X.
- **Waitron, Hovio, Movilo, Sentrix** — product names take no "the". Give the category after the name: "Hovio, for guesthouses".
- **A Netstreet company** — the exact endorsement, linked to https://netstreet.africa. Never "through Netstreet" or "powered by Netstreet".
- **Services** are named in this order: Software development, Automation, AI, Data and analytics, Cloud migration.
- Cloud providers in plain text: AWS, Google Cloud, Microsoft Azure. No provider logos.

## Style preferences

- South African English: optimise, colour, organisation, programme, licence (noun).
- Plain words, short sentences, active voice. Write as "we" to "you".
- No hype, superlatives, exclamation marks or emoji. Avoid revolutionary, cutting-edge, seamless, world-class, leverage, synergy, unlock.
- Sentence case for headings, buttons and labels.
- "→" after a link label that takes you somewhere.
- Money "R 1 497 000", dates "1 December 2026", phone "010 018 0935". Times are Johannesburg time.
- Use active voice and second person. Bold for UI elements. Code formatting for file names, commands and paths.

## Content boundaries

- **Never invent product facts.** Features, limits, prices, hardware, integrations and roles must come from the user, the website or existing pages. Where a fact is missing, leave `{/* TODO (ArgoX): ... */}` and tell the user. Several of these are open in `products/` and `release-notes/products.mdx`.
- Never promise a feature that does not exist yet.
- Only these email addresses may appear: support@, billing@, security@, legal@, careers@ and partners@argox.africa.
- Don't redraw or restyle the logo files in `logo/`. They are final, and copied from the website.
- Don't add release-note entries for releases you cannot verify.
- Don't commit the brand manual PDF or any other source material: `.gitignore` excludes `*.pdf`.
