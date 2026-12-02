# One Price: kickoff

## 1. Setup (about 30 min)
1. Create a public GitHub repo `one-price` and add the MIT license from GitHub's
   license picker, so it shows in the About section.
2. Copy this starter's `.kiro/` and `docs/` folders into the repo root. On macOS,
   press Cmd+Shift+. in Finder to see the hidden `.kiro` folder.
3. Make sure `.gitignore` does not mention `.kiro`.
4. Open the repo in Kiro. Confirm the Playwright MCP server shows as connected
   (it needs Node.js for `npx`). Once it works, pin it to an exact version in
   `.kiro/settings/mcp.json` instead of `@latest`.
5. Create `docs/kiro-journal.md` with a title line. The "Log session" hook
   (below) fills it in.

## 2. Specs: paste these into Kiro's Spec mode, in this order
Let Kiro write requirements.md, design.md and tasks.md for each one. Review and
edit them before running tasks; your edits are part of the story.

### Spec 1: price-autopsy (pure logic, no browser)
> Create a spec called price-autopsy, the core logic of One Price (see steering).
> Input: a list of ghost results (persona id, run number, price as Decimal plus
> currency, or an error/blocked status) and an optional user-reported price.
> Output: a verdict (One price / Prices differ / Inconclusive / Couldn't check),
> which personas differ, the likely factor (device, history, location, or
> unknown), and whether the user's price matches the fresh ghost. Also include
> price extraction from HTML in the steering's order (JSON-LD, microdata,
> OpenGraph, then a pluggable LLM fallback that tests mock out) and price-string
> normalization for formats like "$1,299.00", "1.299,00 €" and "USD 12".
> Treat prices within one cent as equal. A persona counts as consistent only if
> both of its runs agree. In design.md, list correctness properties to test with
> Hypothesis, including: identical prices always give "One price"; the verdict
> does not depend on the order of results; normalization is idempotent;
> formatting then parsing a price returns the same Decimal; a single
> inconsistent persona alone can never produce "Prices differ". Keep tasks.md to
> about 8 tasks, MVP only.

### Spec 2: demo-store
> Create a spec called demo-store: a small spooky storefront called "Grave
> Goods", served by the same FastAPI app at /demo-store, with 5 products. It
> deliberately personalizes prices: higher for iPhone and Safari user agents,
> different for visitors whose cookies show earlier visits, and different by the
> browser's reported timezone. One product shows New York's
> algorithmic-pricing disclosure. Some products include JSON-LD Product/Offer
> markup and some don't, so the LLM fallback gets exercised. A visible banner
> says it is a staged demo. All pricing rules live in one config file. About 6
> tasks.

### Spec 3: ghost-shoppers
> Create a spec called ghost-shoppers in app/ghosts, implementing the five
> personas from product steering. For a URL, run all personas concurrently, each
> twice, capture the rendered HTML and a screenshot, and pass the HTML to the
> price-autopsy extractor. Follow the ghost guardrails steering exactly. Expose
> an async generator that yields each result as soon as it's ready, so the API
> can stream it. Detect blocked pages and report them as blocked. Add a CLI,
> `python -m app.ghosts <url>`, that prints a results table. Tests run only
> against the local demo store. About 8 tasks.

### Spec 4: web-app
> Create a spec called web-app: React + Vite + TypeScript + Tailwind, served by
> FastAPI. Home page: a URL field, an optional "price you saw" field, and a
> "Try the demo store" button. Check page: ghost cards appear one by one as SSE
> events arrive (persona, price, screenshot thumbnail, status), then the price
> autopsy panel shows the verdict, differing personas, likely factor, the list
> of legitimate reasons, the disclosure result, a short Bedrock-written
> explanation of the computed verdict, and the IP-location limitation. Every
> check has a shareable URL. The design is spooky but readable (a graveyard of
> price tags, ghost cards), has accessible contrast and works on mobile.
> Include a Dockerfile for AWS App Runner. About 10 tasks.

## 3. Hooks: create these in Kiro's Agent Hooks panel (describe them in plain words)
- **Test on save:** when a file in `app/autopsy/` or `tests/autopsy/` is
  saved, run `pytest tests/autopsy` and fix any failures.
- **Guardrail reviewer:** when a file in `app/ghosts/` is saved, check the
  change against the ghost guardrails steering and flag any violation before
  continuing.
- **Log session (manual trigger):** append a dated entry to
  `docs/kiro-journal.md` saying what was built, which spec tasks ran, and which
  Kiro features were used (specs, hooks, steering, MCP, PBT). Run it at the end
  of every work block. This becomes your Devpost write-up.

## 4. Where Claude Code fits
Keep implementation inside Kiro's spec tasks. Use Claude Code for side work:
debugging Playwright inside Docker, looking into a specific site's quirks,
drafting the README and blog post. Note in the journal whenever you use it, and
disclose it in the write-up.

## 5. Schedule (Eastern time)
- **Tue evening:** setup, steering, MCP. Run Spec 1 to completion (PBT green).
- **Wed:** Spec 2 and Spec 3. By night, `python -m app.ghosts
  <demo-store-url>` prints a correct table.
- **Thu:** Spec 4, then deploy to App Runner. Try 5 real sites and keep the 1 or
  2 that work for the video. Polish the UI.
- **Fri by noon:** record the video, write the description and Kiro write-up
  from the journal, publish the blog and social posts, submit. Deadline is 5 pm
  ET with no extensions.

## 6. Video outline (under 3 min)
1. 0:00 Hook: "For over a century, a price tag meant everyone paid the same.
   That's quietly dying."
2. 0:20 The problem in one line, with one real news headline on screen.
3. 0:35 Demo store: paste a link, ghosts arrive one by one, "Prices differ",
   the autopsy shows the phone ghost paid more. Say it's staged.
4. 1:30 A real site: show whatever the result honestly is.
5. 2:00 How Kiro built it: specs, PBT catching a bug, hooks, steering, MCP.
6. 2:40 Close: who it's for, and the tagline.

## 7. Verify before you rely on it
- The exact wording of New York's required disclosure, from the statute itself.
- Bedrock model access is enabled in your AWS region. If not, use the Anthropic
  API behind the same interface.
- App Runner instance size: Chromium needs memory, so start at 2 vCPU / 4 GB.
- The Playwright Docker image tag matches your pinned pip version exactly.
