# Mulala landing page

The website for the relaunch of Mulala, a joke app for Mozambique and Angola. The site and the app are in Portuguese.

**[Visit mulala.cc](https://mulala.cc/)** · [The story of the first version](https://malickmanso.com/#case-mulala), launched on Android in 2016 and iOS in 2017

![Two phone screens: the Mulala home page with a large smiling mouth that tells jokes, and the page to ask for a place in the closed test](docs/screenshot.png)

## The closed test

The new app isn't open to everyone yet. People can [ask for a place](https://mulala.cc/grupo.html) if they are 16 or older, have an Android phone and can use the app for 14 days. They get an invitation by email with a Google Play link and an entry code, then tell the team what they liked and what didn't work.

This repository holds the landing page only, not the app.

## How it's built

Plain HTML files with no build step. The fonts, stickers and icons are in this repository. Only the form in `grupo.html` talks to a server.

## See it on your computer

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Put it online with GitHub Pages

Go to Settings → Pages, choose "Deploy from a branch", then `main` and `/ (root)`.

The page lives at https://mulala.cc. The `CNAME` file tells GitHub so. If the address ever changes, update `og:url`, `canonical` and `og:image` near the top of `index.html` too. WhatsApp and Facebook need the full address to show the preview picture.

## What to edit

| What | Where |
| --- | --- |
| Jokes in the mouth | `PIADAS`, near the end of `index.html`. `l` holds the lines, with the punchline last. `a` is the text offered for a sticker. |
| Answers in "Contas uma, vem logo outra" | The list with `id="despique"`. Each tap shows the next line marked `hidden`. |
| Sticker colours | `CORES`, just below the jokes |
| Instagram links | Search for `instagram.com` in `index.html` (four places) |
| Exclusive group | `grupo.html`, with its own preview picture `og-grupo.png`. Its form sends a name and an email address, used only to give access. |
| Preview picture | `og.png`, 1200 × 630 pixels |
| Privacy, rules and account deletion | `privacidade.html`, `regras.html`, `apagar-conta.html`. Google Play links to them, so keep the names. Change the date at the top when the text changes. |

DM Sans is used under the SIL Open Font License, in `fonts/OFL.txt`.
