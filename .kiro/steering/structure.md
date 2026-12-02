---
inclusion: always
---

# Project structure

```
app/
  main.py          FastAPI app: routes, SSE endpoint, serves the built frontend
  ghosts/          persona definitions and the Playwright runner
  autopsy/         price extraction, normalization, comparison, verdict
  disclosure/      disclosure-label scanner
  explain/         Bedrock call that explains an already-computed verdict
  storage/         saved checks for shareable result pages
demo_store/        the staged "Grave Goods" store, mounted at /demo-store
web/               React frontend
tests/             pytest + Hypothesis, mirrors app/
docs/
  kiro-journal.md  running log of how Kiro was used (feeds the Devpost write-up)
.kiro/             specs, steering, hooks, MCP settings. Never gitignored.
```

Naming: snake_case for Python modules, PascalCase for React components. One
module per concern; avoid files longer than about 300 lines.
