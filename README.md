# Quorum

Agile market leverage for middle-power AI regulation. An interactive analysis desk and demo in a single HTML file.

## What it does
- Estimates each member's share of a developer's non-US revenue from usage and GDP proxies.
- Finds the market share a coalition needs before refusing costs a developer more than complying.
- Computes Shapley-Shubik and Banzhaf power indices across coalitions of twelve members.
- Signs commitments with BLS12-381 and seals them under a jointly generated key (Feldman VSS, 7 of 12).
- Walks through a demo as an EU policy officer.

## Run it
Open `index.html` in a browser, or serve it with `python3 -m http.server` and visit http://localhost:8000.
There is no build step. Fonts load from Google Fonts.

To host it, use GitHub: Settings → Pages → Deploy from a branch → `main`, `/ (root)`.

## Limitations
- The shared team workspace relies on Claude's artifact database. Elsewhere the page runs for one user, and on-screen instructions about sharing do not apply.
- This is a demo. Key generation and signing all run in one browser, so it is not a production security design.
- No developer publishes revenue by country. Country shares are model estimates.
- Compliance costs are planning assumptions, and delegation positions are illustrative.
- It does not model partial product withdrawal, precedent effects or political will.
- OpenAI figures are low confidence.
- Figures are stated as of October 2026. Sources are listed in the app under "Methodology and sources"; check them before citing.

## Code
The application and the bundled cryptography are all in `index.html`. The bundled library code is minified.
Third-party licenses are in `THIRD_PARTY_LICENSES.txt`.
