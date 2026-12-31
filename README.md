# Mulala landing page

The "coming soon" page for Mulala, a Portuguese-language joke app for Mozambique and Angola.

It is one HTML file with no build step and no outside requests. The fonts, stickers and icons are in this repository.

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
| Preview picture | `og.png`, 1200 × 630 pixels |
| Privacy, rules and account deletion | `privacidade.html`, `regras.html`, `apagar-conta.html`. Google Play links to them, so keep the names. Change the date at the top when the text changes. |

DM Sans is used under the SIL Open Font License, in `fonts/OFL.txt`.
