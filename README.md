# Preventivatore Energia

A quotation tool for electricity and gas. It collects what the customer uses and pays today, compares the configured offers and promotions, and produces a PDF the store can hand over.

The interface is in Italian.

**Live page:** https://mbrp95.github.io/Preventivatore/

Portfolio: https://mbrp95.github.io/

## Problem

An energy offer is not a single price. The person in the store has to start from the customer’s consumption and current spend, decide whether electricity, gas or both belong in the quote, apply the promotion that is actually on the list, and leave with a document. Doing that from memory or from a generic spreadsheet hides the commercial rule inside the calculation.

## Solution

The same application has two doors.

- **Cliente** — the customer estimates a saving and looks at the electricity and gas offers that fit.
- **Shop Assistant** — the store builds the quotation, keeps it in a folder on the computer, and exports a PDF.

The commercial requirement and the screen follow each other: customer identity, store identity, which services are in scope, then the numbers, then the file. Price lists are maintained separately from the individual quote, so a promotion change is a list change rather than an edit inside an old PDF.

## Main features

Verified from the public pages and source:

- Choice between customer and shop assistant on the entry page.
- Customer and consultant details, then electricity, gas, or both.
- Offer comparison. The interface includes Fix, Flex and Flat variants, and can place Flat and Fix/Flex in the same PDF.
- Preview before saving.
- Local archive of quotations in a folder chosen on the computer.
- PDF generation. A PDF library is bundled in the page.
- A price-list editor (`modifica_listini.html`) for the lists the quotations use.
- Sign-in for the shop assistant and an admin when the page is opened from GitHub Pages.

The exact tariff formula is configuration in the price lists. This README does not restate a rate that was not verified as a fixed rule.

## How it is used

1. The visitor chooses Cliente or Shop Assistant.
2. The shop assistant signs in. On GitHub Pages the sign-in path uses Firebase Authentication. A local password path also exists for offline use. Passwords are not stored in the page.
3. The assistant selects a folder on the computer. Quotations and customer records for that archive stay in that folder. The worker comment in `worker/index.js` states that quotations are not stored in the session store.
4. The form records the customer, the store and the consultant, then electricity and/or gas consumption and current spend.
5. The page previews the quotation, can save it, and can build the PDF.
6. Publishing a price list is a separate admin action. The Cloudflare Worker is written to commit that list through the GitHub contents API. The required tokens are runtime secrets, not files in this repository.

```text
Browser
  ├─ Entry: Cliente or Shop Assistant
  ├─ Quotation form, preview, PDF
  ├─ Local folder (offline archive)
  ├─ Firebase Authentication and Firestore (online sign-in and profiles)
  └─ Cloudflare Worker
        ├─ session checks for the protected actions
        └─ price-list publish to this repository
```

`wrangler.jsonc` names the worker `preventivatore` and binds a KV namespace called `SESSIONS`. `.dev.vars.example` lists the secret names and leaves the values empty: `SELLER_PASSWORD`, `ADMIN_PASSWORD`, `GITHUB_TOKEN`, `OFFLINE_SIGNING_JWK`.

## Technologies

Present in the repository:

- HTML, CSS and JavaScript.
- A bundled PDF library for the quotation document.
- Firebase Authentication and Firestore (`firebase-config.js`, `firestore.rules`).
- A Cloudflare Worker (`worker/`) and Wrangler configuration.
- GitHub Pages for the public entry page.

## Screenshots

Public entry page, captured from GitHub Pages. No customer quotation is shown.

![Preventivatore Energia public entry: Cliente and Shop Assistant](docs/screenshots/live-home.webp)

## Demonstration

Live entry page: <https://mbrp95.github.io/Preventivatore/>

The public entry page loads. The signed-in quotation flow was not re-tested while writing this file, because that requires store credentials. The public `/api/public-index` path currently returns HTTP 404; this README does not claim that every API on the live page works.

The files in `assets/layout-refresh/` are layout graphics, not screenshots of a completed quote. No quotation screenshot is added here, because a real quote would contain customer data.

Locally, serve the folder and open `index.html`. Shop-assistant and admin passwords, and the signing key, come from the environment described in `.dev.vars.example`. Do not put real values in the repository.

```bash
python3 -m http.server 8766 --bind 127.0.0.1
```

## Limitations

- The customer-facing saving text is only as good as the price list loaded for that period. The tool tells the operator to check commercial conditions before handing over a real quotation.
- Online sign-in and the worker are separate from the local folder. A store that cannot reach Google or Cloudflare cannot use those online steps; the local HTML path is the documented fallback.
- This public repository is the portfolio copy. A separate working copy is private and is not a portfolio project.

## Role

The work behind this tool is the commercial analysis: which questions the quote must ask, which promotions can be combined, and what the customer must receive on paper. Development was coordinated with AI assistance and checked against that workflow.
