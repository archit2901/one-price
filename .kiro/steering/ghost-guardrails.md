---
inclusion: fileMatch
fileMatchPattern: "app/ghosts/**"
---

# Ghost shopper guardrails

These apply to every change in app/ghosts. They keep One Price a polite,
user-initiated checker rather than a scraper.

- Ghosts run only when a user starts a check. No background crawling or
  scheduled scraping.
- Per check: one page load per persona per run, at most 2 runs per persona, and
  at most 5 pages open at once.
- Never log in, enter payment details, add to cart, or start a checkout.
- No stealth plugins, CAPTCHA solvers, proxies, or fingerprint tricks beyond
  Playwright's standard device emulation. If a site blocks us, report
  "Couldn't check" and stop. Never retry around a block.
- Detect blocks explicitly (HTTP 403/429, CAPTCHA or "access denied" pages) and
  label them as blocked, not as "no price found".
- Honor a per-domain denylist in config so any site can be excluded on request.
- Hard timeouts: 30 seconds per page, 90 seconds per check.
- Close every browser context after use; never reuse one persona's context for
  another persona.
