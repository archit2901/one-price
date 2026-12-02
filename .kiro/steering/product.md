---
inclusion: always
---

# One Price: product steering

## What it is
One Price resurrects the price tag: the idea that everyone sees the same price.
A user pastes a product link. A crew of "ghost shoppers" (automated browser
personas) loads the page at the same moment, and One Price shows a side-by-side
"price autopsy" of what each ghost saw.

Kiroween 2026 entry, Resurrection category. The dead technology we bring back is
the fixed, same-for-everyone price tag, which surveillance (personalized) pricing
is quietly replacing.

## Who it's for
- Shoppers who suspect the price they see depends on who they are.
- Journalists and consumer advocates who need quick, screenshot-backed evidence.

## Core flow (MVP)
1. User pastes a product URL and, optionally, the price they saw themselves.
2. Ghost shoppers run; each persona loads the page twice to filter out noise.
3. Results stream into the UI as each ghost returns.
4. Price autopsy: price and screenshot per ghost, the verdict, the likely factor,
   and the disclosure check.
5. Every check gets a shareable result page.

## Ghost shoppers
- fresh: desktop Chromium, empty profile, en-US, America/New_York
- phone: Playwright iPhone device emulation (WebKit)
- mac: desktop WebKit (Safari-like)
- returning: desktop Chromium that browses the site's home and a category page
  first, so it arrives with cookies and history
- elsewhere: desktop Chromium with a different timezone, locale and geolocation
  (e.g. America/Los_Angeles)

Known limitation, shown honestly in the UI: every ghost shares the server's IP
address, so pricing based on IP location cannot be tested.

## Verdicts (wording matters)
- "One price": every ghost that succeeded saw the same price (within tolerance).
- "Prices differ": at least two ghosts consistently saw different prices.
- "Inconclusive": the same persona saw different prices across its two runs, or
  too few ghosts succeeded.
- "Couldn't check": the site blocked automated browsers or no price was found.

If the user entered their own price, also report whether it matches what the
fresh ghost saw.

## Disclosure check
New York requires a disclosure when a price is set by an algorithm using personal
data. Scan each ghost's page for that disclosure and report found / not found.

## Tone rules
- Report what was observed. Never accuse a retailer: say "prices differ", never
  "you're being ripped off".
- Always list legitimate reasons prices can differ: location-based tax or
  shipping, stock, A/B tests, time of day.
- The spooky theme lives in visuals and labels (ghosts, autopsy, a graveyard of
  price tags). Result text stays plain and precise.

## Non-goals
- No accounts, logins, carts, checkout or purchases.
- No bypassing CAPTCHAs or bot protection, and no proxies.
- No mobile app. A Chrome extension is a stretch goal only.

## Demo store
"Grave Goods" at /demo-store is a staged store that deliberately personalizes
prices so the demo always works. The UI must label it clearly as staged.
