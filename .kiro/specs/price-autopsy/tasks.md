# Implementation Plan: Price Autopsy

## Overview

Build the deterministic Price Autopsy core in Python 3.12, bottom-up along the
module dependency order in the design: `money.py` → `normalize.py` →
`extract.py` → `report.py` → `engine.py`. Each step adds its Hypothesis
property tests right next to the code they check, so errors surface early. The
last implementation step wires likely factors and the user-price match into
`build_report` and exports the public API from `app/autopsy/__init__.py`.

Scope rules for every task:
- Only touch `app/autopsy/`, `tests/`, `requirements.txt` and `pytest.ini`.
- Use only the project virtualenv: `.venv/bin/pip` and `.venv/bin/python -m pytest -q`.
- No network calls, no Bedrock/`boto3` import, no storage, API or browser code.
  The LLM fallback is always a test fake.
- Money amounts are always `Decimal`, never float.

## Tasks

- [ ] 1. Set up dependencies, test configuration and package skeleton
  - Write `requirements.txt` with `beautifulsoup4==4.15.0`, `pytest==9.2.0`, `hypothesis==6.170.27`
  - Install with `.venv/bin/pip install -r requirements.txt`, then run `.venv/bin/pip freeze` and pin every transitive dependency (for example `soupsieve==4.1.4`, `typing-extensions`, `pluggy`, `iniconfig`, `packaging`, `sortedcontainers`, `attrs`) to the exact reported version in `requirements.txt`
  - Add root `pytest.ini` with `[pytest]` and `testpaths = tests`
  - Create `app/autopsy/__init__.py` (package marker; exports are added in task 7.1)
  - Create `tests/__init__.py` and `tests/autopsy/__init__.py` so tests can import `tests.autopsy.strategies`
  - Create `tests/conftest.py` that registers and loads a Hypothesis profile with `max_examples=100` and `deadline=None`
  - Add `tests/autopsy/test_smoke.py` that imports `app.autopsy` so pytest collects at least one test
  - Confirm `.venv/bin/python -m pytest -q` passes
  - _Requirements: 12.13 (pure-Python, offline tooling); supports all requirements_

- [ ] 2. Implement the Money type, tolerance comparison and canonical formatting
  - [ ] 2.1 Implement `app/autopsy/money.py` and the base test strategies
    - Frozen `Money(amount: Decimal, currency: str)` dataclass; `__post_init__` raises `TypeError` naming the received type for a non-`Decimal` amount (including `int` and `float`), `ValueError` including the amount for NaN or infinity, and rejects a currency that is not three uppercase ASCII letters; the amount is kept unchanged
    - `MINOR_UNITS` table (USD, EUR, GBP, INR = 2; JPY = 0; default 2), `minor_units()`, `PRICE_TOLERANCE = Decimal("0.01")`
    - `amounts_equal(a, b)`: `False` when currencies differ, else `abs(a.amount - b.amount) <= PRICE_TOLERANCE` with no rounding or quantizing
    - `format_money(m)`: ISO code, one space, `format(amount, "f")` padded with trailing zeros to at least the minor-unit digits and never truncated
    - Create `tests/autopsy/strategies.py` with `currencies()`, `amounts()` (`st.decimals`, `places` 0–4, no NaN/infinity) and `moneys()`
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 11.1, 11.2, 11.3, 13.1, 13.2, 13.3_

  - [ ] 2.2 Write property test for tolerance comparison in `tests/autopsy/test_money.py`
    - **Property 8: Tolerance is symmetric and respects the exact boundary**
    - Include `@example` cases USD 10.004 vs USD 10.014 (equal) and USD 10.00 vs USD 10.011 (not equal)
    - **Validates: Requirements 3.1, 3.2, 3.4, 3.5, 3.6, 3.7**

  - [ ]* 2.3 Write unit tests for Money validation and formatting in `tests/autopsy/test_money.py`
    - `float`/`int` amounts rejected with the type named; NaN and infinity rejected; different currencies never equal
    - Formatting examples: `JPY 1200`, `USD 1299.00` from `Decimal("1299")`, and an amount with more places than the currency defines
    - _Requirements: 3.3, 11.2, 11.3, 13.2, 13.3_

- [ ] 3. Implement price-string normalization
  - [ ] 3.1 Implement `app/autopsy/normalize.py`
    - `ParseError(Exception)` carrying `original` and `reason`
    - `normalize(text, currency_hint=None) -> Money`: strip whitespace, NBSP (`\u00a0`) and thin spaces (`\u2009`, `\u202f`); detect a leading or trailing ISO code (with or without a space) or the symbols `$ € £ ¥ ₹`; apply the separator rules from the design table; build the amount with `Decimal(digit_string)`
    - Currency resolution: ISO code in the string, then symbol (a bare `$` yields to the hint, else USD), then the hint, else `ParseError`
    - `ParseError` with the original string for: no amount, unrecognized currency marker, negative amount, missing currency without a hint, and the defensive both-separators guard
    - Add a `price_strings()` strategy to `tests/autopsy/strategies.py` that builds strings whose expected Money is known by construction
    - _Requirements: 10.1, 10.2, 10.3, 10.4, 10.5, 10.6, 10.7, 10.8, 10.9, 10.10, 10.11, 10.12, 10.13, 10.15_

  - [ ] 3.2 Write property test for normalization idempotence in `tests/autopsy/test_normalize.py`
    - **Property 3: Normalization is idempotent**
    - **Validates: Requirements 10.14, 11.5**

  - [ ] 3.3 Write property test for format-then-parse round trip in `tests/autopsy/test_normalize.py`
    - **Property 4: Format then parse round-trips Money**
    - **Validates: Requirements 11.4, 10.13, 13.1**

  - [ ] 3.4 Write example tests for the Normalizer in `tests/autopsy/test_normalize.py`
    - `"$1,299.00"` → USD 1299.00, `"1.299,00 €"` → EUR 1299.00, `"USD 12"` → USD 12
    - Each separator rule (`"1,299"`, `"1.299"`, `"12,5"`, `"1.2345"`, `"1.299.000"`), bare `$` as USD, hint overriding a bare `$`, NBSP and thin-space trimming
    - Parse errors (no amount, unknown marker, negative, no currency and no hint) include the original string
    - _Requirements: 10.1, 10.2, 10.3, 10.4, 10.5, 10.6, 10.7, 10.8, 10.9, 10.10, 10.11, 10.12_

- [ ] 4. Implement HTML price extraction with a pluggable LLM fallback
  - [ ] 4.1 Implement `app/autopsy/extract.py`
    - `LLMFallback` `typing.Protocol` with `extract_price(visible_text) -> tuple[str, str | None] | None`
    - Frozen `ExtractionResult(money, method, error=None)`
    - `extract_price(html, llm=None)` using one `BeautifulSoup(html, "html.parser")`: JSON-LD (skip invalid JSON, walk `@graph`, first Offer with a price, offers as list), then microdata (`content` attribute or text, currency from `itemprop="priceCurrency"`), then OpenGraph (`product:price:*` or `og:price:*`), then the LLM fallback
    - A structured price that fails to normalize falls through to the next method; return on the first success without calling later methods
    - `visible_text(html)`: decompose `script`, `style`, `noscript`, `get_text(" ")`, collapse whitespace; pass the first 20,000 characters to the fallback
    - Fallback raising, returning `None`, or returning an unparseable candidate gives a not-found result with the reason; no fallback configured gives a not-found result
    - _Requirements: 12.1, 12.2, 12.3, 12.4, 12.5, 12.6, 12.7, 12.8, 12.9, 12.10, 12.11, 12.12, 12.13_

  - [ ] 4.2 Write property test for extraction order in `tests/autopsy/test_extract.py`
    - Create `tests/autopsy/fakes.py` with a call-recording `FakeLLMFallback` that returns a scripted result or raises
    - **Property 13: Extraction honors method precedence and lazy fallback**
    - **Validates: Requirements 12.5, 12.6, 12.11, 12.12**

  - [ ] 4.3 Write example tests for each extraction method in `tests/autopsy/test_extract.py`
    - JSON-LD `@graph` with an `offers` list; microdata via `content` and via text; OpenGraph `product:price:*` and `og:price:*`; invalid JSON-LD script skipped; unparseable structured price falls through
    - LLM path: success with method `llm`; fallback raises, returns `None`, or returns garbage gives not-found with a reason; no fallback gives not-found; the fallback receives at most 20,000 characters with script/style text removed
    - _Requirements: 12.1, 12.2, 12.3, 12.4, 12.5, 12.7, 12.8, 12.9, 12.10_

- [ ] 5. Implement report data types and JSON serialization
  - [ ] 5.1 Implement `app/autopsy/report.py`
    - Shared types used by both the report and the engine (kept here so `engine.py` can import them without a circular import): `Persona`, `PERSONA_ORDER`, `RunStatus`, `ExtractionMethod`, frozen `GhostResult(persona, run, status, money=None, method=None, error=None)`, and `ValidationError(ValueError)`
    - Frozen `RunSummary`, `PersonaSummary`, `AutopsyReport` dataclasses as in the design; `LEGITIMATE_REASONS` constant tuple
    - `to_dict(report)`: Money amounts as strings from the `Decimal`; omit `consensus_price` for non-consistent personas and `method` for runs without one; ordered lists for differing personas, blocked personas and likely factors
    - `from_dict(data)`: rebuild the report, raising `ValidationError` naming the field for any missing field or value outside the Glossary sets
    - _Requirements: 8.1, 8.2, 8.3, 9.1, 9.2, 9.4, 9.5, 9.6, 9.7, 9.8_

  - [ ] 5.2 Write property test for report JSON round trip in `tests/autopsy/test_report.py`
    - Add a `reports()` strategy to `tests/autopsy/strategies.py` that builds valid `AutopsyReport` values directly (consensus price only on consistent personas, methods only on priced runs)
    - Round trip through `to_dict`, `json.dumps`, `json.loads(..., parse_float=Decimal)` and `from_dict`
    - **Property 6: Report JSON round-trip**
    - **Validates: Requirements 9.1, 9.3**

  - [ ]* 5.3 Write unit tests for serializer edge cases in `tests/autopsy/test_report.py`
    - `consensus_price` and `method` keys omitted when absent; `from_dict` errors name a missing field and an out-of-set verdict
    - _Requirements: 9.4, 9.5, 9.8_

- [ ] 6. Implement the autopsy engine: validation, classification and verdict
  - [ ] 6.1 Implement input validation and persona classification in `app/autopsy/engine.py`
    - Import and re-export `Persona`, `PERSONA_ORDER`, `RunStatus`, `GhostResult`, `ValidationError` from `report.py`
    - Validate: unknown persona, run not 1 or 2, duplicate persona/run, priced run without money, negative amount or bad currency, unknown method, method on a non-priced run; each error names the persona id and run number where relevant
    - Treat missing runs as no-price runs; classify each persona as consistent (consensus = lower price), inconsistent (prices or currencies differ) or unconfirmed (fewer than two priced runs); build `PersonaSummary` values with run statuses, money and methods
    - Compute `Blocked_Personas` in `PERSONA_ORDER`
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7, 1.8, 1.9, 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7, 2.8, 2.9, 2.10_

  - [ ] 6.2 Implement baseline, differing personas, verdict precedence and `build_report` in `app/autopsy/engine.py`
    - Baseline: fresh consensus when fresh is consistent; otherwise the consensus price matching the most consistent personas, ties broken by currency code then lowest amount; no baseline when no persona is consistent
    - Differing personas: consistent personas not equal to the baseline, in `PERSONA_ORDER`
    - Verdict by the seven-rule precedence in the design (`blocked`, `no_price_found`, `mixed_currencies`, `inconsistent_persona`, `too_few_personas`, `prices_differ`, `one_price`); no currency conversion
    - `build_report(results, user_price=None)` assembles the `AutopsyReport` with `LEGITIMATE_REASONS`; until task 7.1, set `likely_factors=()` and `user_price_match` to `not_provided` when no user price is given and `unavailable` otherwise
    - Add `ghost_results()` and `result_lists()` strategies to `tests/autopsy/strategies.py`
    - _Requirements: 3.3, 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7, 4.8, 4.9, 4.12, 4.13, 4.14, 5.1, 5.2, 5.3, 5.4, 5.5, 5.6, 8.1, 8.3_

  - [ ] 6.3 Write property test for identical prices in `tests/autopsy/test_engine_properties.py`
    - **Property 1: Identical prices give "One price"**
    - **Validates: Requirements 4.6, 4.10**

  - [ ] 6.4 Write property test for order independence in `tests/autopsy/test_engine_properties.py`
    - **Property 2: Report is independent of result order**
    - **Validates: Requirements 4.8, 4.9**

  - [ ] 6.5 Write property test for a lone inconsistent persona in `tests/autopsy/test_engine_properties.py`
    - **Property 5: A lone inconsistent persona never gives "Prices differ"**
    - **Validates: Requirements 4.3, 4.11**

  - [ ] 6.6 Write property test for the verdict value set in `tests/autopsy/test_engine_properties.py`
    - **Property 7: Verdict is always one of the four strings**
    - **Validates: Requirements 4.7, 8.3**

  - [ ] 6.7 Write property test for mixed currencies in `tests/autopsy/test_engine_properties.py`
    - **Property 9: Mixed currencies never give "One price" or "Prices differ"**
    - **Validates: Requirements 4.12, 3.3, 4.14**

  - [ ] 6.8 Write property test for blocked runs in `tests/autopsy/test_engine_properties.py`
    - **Property 10: Blocked runs change the verdict only when no run is priced**
    - **Validates: Requirements 4.13, 2.10**

  - [ ] 6.9 Write example tests for validation and verdict precedence in `tests/autopsy/test_engine.py`
    - One failing input per validation rule, checking the message names the persona id and run number
    - One representative input per verdict reason; a fresh-inconsistent baseline tie-break case; blocked personas listed in order; one blocked plus one priced run gives an unconfirmed persona
    - _Requirements: 1.2, 1.3, 1.4, 1.5, 1.6, 1.7, 1.8, 1.9, 2.1, 2.2, 2.3, 2.4, 2.6, 2.8, 2.9, 2.10, 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.12, 5.1, 5.2, 5.5_

- [ ] 7. Implement likely factors and the user-price match, and export the public API
  - [ ] 7.1 Implement likely factors and user-price match in `app/autopsy/engine.py` and wire them into `build_report`
    - Likely factors: distinct factor categories of the differing personas in the order `device`, `history`, `location` when the verdict is "Prices differ" and fresh is consistent; `("unknown",)` when "Prices differ" and fresh is not consistent; empty otherwise
    - User-price match: `not_provided`, `matches`, `differs` or `unavailable` against the fresh consensus price, computed after and independently of the verdict
    - Replace the placeholders from task 6.2
    - Export the public API (`Money`, `format_money`, `amounts_equal`, `normalize`, `ParseError`, `extract_price`, `LLMFallback`, `ExtractionResult`, `GhostResult`, `AutopsyReport`, `build_report`, `to_dict`, `from_dict`, `ValidationError`) from `app/autopsy/__init__.py`
    - _Requirements: 6.1, 6.2, 6.3, 6.4, 6.5, 6.6, 7.1, 7.2, 7.3, 7.4, 7.5_

  - [ ] 7.2 Write property test for likely factors in `tests/autopsy/test_engine_properties.py`
    - **Property 11: Likely factors are empty unless the verdict is "Prices differ"**
    - **Validates: Requirements 6.1, 6.5, 6.6**

  - [ ] 7.3 Write property test for user-price independence in `tests/autopsy/test_engine_properties.py`
    - **Property 12: User price never changes the verdict**
    - **Validates: Requirements 7.5, 4.9**

  - [ ] 7.4 Write example tests for likely factors and user-price match in `tests/autopsy/test_engine.py`
    - Differing [phone, mac] → [`device`]; [returning] → [`history`]; [phone, elsewhere] → [`device`, `location`]
    - Each user-price-match value: no user price, matching within tolerance, differing, fresh not consistent
    - _Requirements: 6.2, 6.3, 6.4, 7.1, 7.2, 7.3, 7.4_

- [ ] 8. Final checkpoint - Ensure all tests pass
  - Run `.venv/bin/python -m pytest -q` and confirm the full suite passes with every property test at `max_examples >= 100`
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for a faster MVP. Only two minor unit-test sub-tasks (2.3, 5.3) are optional; every property-based test sub-task is required.
- Each property test carries the comment `# Feature: price-autopsy, Property N: <text>` and `@settings(max_examples=100)`.
- `Persona`, `PERSONA_ORDER`, `RunStatus`, `GhostResult` and `ValidationError` live in `report.py` and are re-exported by `engine.py`. This avoids a circular import between `engine.py` and `report.py`; the public names match the design.
- Property 6 draws reports from a direct `reports()` strategy so it can run before the engine exists. That strategy covers every valid `AutopsyReport`, which is what Requirement 9.3 states, and includes the reports `build_report` produces.
- Engine property tests are kept in `tests/autopsy/test_engine_properties.py` and example tests in `tests/autopsy/test_engine.py` to stay under about 300 lines per file.

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1"] },
    { "id": 1, "tasks": ["2.1"] },
    { "id": 2, "tasks": ["2.2"] },
    { "id": 3, "tasks": ["2.3", "3.1"] },
    { "id": 4, "tasks": ["3.2", "4.1"] },
    { "id": 5, "tasks": ["3.3", "4.2"] },
    { "id": 6, "tasks": ["3.4", "4.3", "5.1"] },
    { "id": 7, "tasks": ["5.2", "6.1"] },
    { "id": 8, "tasks": ["5.3", "6.2"] },
    { "id": 9, "tasks": ["6.3", "6.9"] },
    { "id": 10, "tasks": ["6.4"] },
    { "id": 11, "tasks": ["6.5"] },
    { "id": 12, "tasks": ["6.6"] },
    { "id": 13, "tasks": ["6.7"] },
    { "id": 14, "tasks": ["6.8"] },
    { "id": 15, "tasks": ["7.1"] },
    { "id": 16, "tasks": ["7.2", "7.4"] },
    { "id": 17, "tasks": ["7.3"] },
    { "id": 18, "tasks": ["8"] }
  ]
}
```
