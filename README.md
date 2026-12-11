# 🔔 Ultramint Pulse Live

A zero-install, single-file live monitor for **ULTRAMINT** Social prediction
markets ([ultramint.xyz](https://ultramint.xyz)) with personal threshold alerts.
No signup, no API key, no backend, no build step — one `index.html`.

## Features

- **Live market board** — every open "Social" market with the current
  probability of each outcome, traders, trades and time-to-close
  (Town markets are excluded)
- **Personal alert threshold** — set e.g. 65% and any outcome crossing it gets
  a highlighted card, an in-page toast and (if permitted) a browser
  notification
- **Recent alerts feed** — persisted on the visitor's own device
  (`localStorage`), nothing leaves the browser
- **Search / sort / filter** — by probability, closing time or activity
- **Bilingual UI** — English (default) / فارسی, one-click toggle
- **Mobile-first dark UI** — responsive single-column on phones
- **Connection diagnostics panel** — shows exactly which public relay is
  serving the data, with per-relay latency/errors
- **Never blank** — if no relay is reachable, a built-in real snapshot of the
  API (Dec 3, 2026) is shown while the page keeps retrying in the background

## How the live data works

Data comes from ULTRAMINT's **official public, keyless API**
(`https://api.ultramint.xyz/v1/markets`, polled every 15–60 s). The API only
sends CORS headers to ultramint.xyz itself, so a browser page reads it through
public CORS relays; the page races all relays, pins the fastest working one,
and shows the winner in the status pill
(`LIVE · via <relay>` vs `SNAPSHOT · retrying`).

## Run it

Nothing to build or install:

- **Locally:** open `index.html` in any browser, or
- **GitHub Pages:** repo → *Settings* → *Pages* → deploy from the `main`
  branch → your page is live at `https://<user>.github.io/<repo>/`, or
- **Any static host:** drag `index.html` into Netlify Drop / tiiny.host /
  Cloudflare Pages.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app — HTML + CSS + JS in one self-contained file |
| `LICENSE` | MIT |

## Disclaimer

Not financial advice. Prediction-market probabilities are market-implied, not
guaranteed outcomes. This is an unofficial community tool; ULTRAMINT is not
affiliated with or endorsing it. Data © ULTRAMINT, read from their public API.
