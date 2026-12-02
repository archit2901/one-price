---
inclusion: always
---

# Tech steering

## Stack
- Python 3.12, FastAPI, Playwright for Python (Chromium and WebKit)
- Frontend: React + Vite + TypeScript + Tailwind, built to static files and
  served by FastAPI
- LLM: Amazon Bedrock (Claude), used only as a fallback for price extraction and
  to write a plain-English explanation of a verdict the code already computed
- Tests: pytest + Hypothesis (property-based tests for parsing and comparison)
- Deploy: one Docker container on AWS App Runner, built from the official
  Playwright Python image. The image tag must exactly match the pinned
  `playwright` pip version.
- Results stream to the browser with Server-Sent Events

## Rules
- Deterministic code computes the verdict. The LLM never decides it; it may only
  explain it.
- Price extraction order: JSON-LD schema.org Product/Offer, then microdata or
  meta itemprop, then OpenGraph product tags, then the LLM fallback on visible
  text. Record which method found each price.
- Money is `Decimal` plus an ISO 4217 currency code. Never float.
- Every ghost result stores: persona id, run number, requested URL, final URL,
  HTTP status, price, currency, extraction method, screenshot path, timestamp,
  and error (if any).
- Pin every dependency to an exact version.
- Keep it simple: one process, no queues, no Kafka, no microservices.
- Secrets come from environment variables and are never committed.
- Tests for ghost code run against the local demo store, never real sites.
