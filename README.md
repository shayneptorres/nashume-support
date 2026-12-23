# Nashume Score Tracker — Support

Public support page for the iOS app **Nashume Score Tracker**, served via GitHub
Pages. This repo exists only to host that page — the app source lives in a
separate private repo.

The live page is the **Support URL** on the App Store listing, so it must stay
reachable. Apple checks it during review.

## Editing

`index.html` is the whole site — no build step, no dependencies. Edit it and
push; GitHub Pages redeploys in about a minute.

## Updating for a release

Do this for every version with something people will notice:

1. Add the version to the top of **Changelog** in `index.html`, with its App Store
   release date. Move the `open` attribute to the new entry.
2. Read through **Common questions**. Fix any answer the release changes, and add
   one for each new feature people may need help with.
3. Merge once the version is live on the App Store, so the page never describes
   something people can't get yet.

## Setup (already done, recorded for reference)

Settings → Pages → Source: **Deploy from a branch**, branch `main`, folder `/ (root)`.
