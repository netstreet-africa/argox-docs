# Writing for the ArgoX docs

## Voice

ArgoX sounds like a capable engineer explaining things to a business owner: plain, specific and calm.

- **Say what is true.** Describe what the software does today. Never promise a feature that does not exist yet. If you don't know, leave a `{/* TODO (ArgoX): ... */}` comment rather than guessing.
- **Plain words, short sentences, active voice.** Start with the reader's problem, then say what ArgoX does about it.
- **Write as "we" to "you"**, "your business", "your team".
- **Stay calm.** No hype, superlatives, exclamation marks or emoji. Avoid revolutionary, cutting-edge, seamless, world-class, leverage, synergy and unlock.
- **South African English:** optimise, colour, organisation, programme, licence (noun).

## Mechanics

- Write the name **ArgoX**: capital A, capital X, one word. Never ARGOX, Argox or Argo X.
- Product names are Waitron, Hovio, Movilo and Sentrix, with no "the". Give the category after the name: "Hovio, for guesthouses".
- Sentence case for headings, buttons and labels: "See what we build", not "See What We Build".
- Put "→" after a link label that takes you somewhere: `[Talk to us →](https://argox.africa/contact)`.
- Money is "R 1 497 000", dates are "1 December 2026", phone numbers are "010 018 0935". Times are Johannesburg time.
- Name cloud providers in plain text: AWS, Google Cloud and Microsoft Azure.
- The endorsement is exactly "A Netstreet company", linked to https://netstreet.africa. Never "through Netstreet" or "powered by Netstreet".
- Only these email addresses may appear: support@, billing@, security@, legal@, careers@ and partners@argox.africa.

## Pages

- Frontmatter needs `title` and `description`. `icon` is optional and comes from Font Awesome.
- No `#` heading in the body: `title` renders it. Start at `##`.
- Internal links are root-relative with no extension: `/products/waitron`.
- Images live in `/images/`, are referenced root-relative, and always have alt text.
- Add every new page to `navigation` in `docs.json`, or it will not appear in the sidebar.

## Bands

Section landing pages open with an ArgoX Blue band. Keep them to landing pages: reference pages
stay on white.

```mdx
<div className="argox-band">
  <p className="argox-eyebrow">Software · Data · Automation · AI · Cloud</p>
  <p className="argox-title">We start with the problem, not the <em>technology</em>.</p>
  <p className="argox-lead">One or two sentences, no more.</p>
  <div className="argox-actions">
    <a className="argox-btn" href="/products/overview">See the products →</a>
    <a className="argox-btn argox-btn--ghost" href="/services/overview">See the services →</a>
  </div>
</div>
```

- `<em>` marks the one On-blue Accent word in the headline. Use it once, or not at all.
- `argox-band--closing` is the closing band above the footer. One per page at most.
- `argox-panel` is the Navy panel for a short, emphasised block inside a light section.
- One primary button per page: the white `argox-btn`. The ghost button sits beside it.

## Release notes

One `<Update>` per release, newest first, on the page for that area:

- `release-notes/products.mdx` for Waitron, Hovio, Movilo and Sentrix.
- `release-notes/website.mdx` for argox.africa and these docs.

```mdx
<Update label="12 January 2027" description="Waitron" tags={["Waitron"]}>
  ## Split bills at the till
  A table's bill can now be split by seat or by item before payment.
  Nothing changes for tables that pay in full.
</Update>
```

- `label` is the date the change went live, and must be unique on the page. It becomes the anchor link.
- `tags` name the products or areas affected, so readers can filter.
- The body says what is different and what, if anything, the reader must do.
- Publish an entry when the change reaches the people using the software, not when development finishes.
- Leave out work that changes nothing for them, such as a library upgrade.
- Don't set `mode` on a release-notes page: it hides the filters and the table of contents.

## Before you commit

```bash
npx mint@latest validate
npx mint@latest broken-links
```
