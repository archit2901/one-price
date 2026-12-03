# Design Document

## Overview

Price Autopsy is the deterministic core of One Price. It takes the results of
the five ghost shoppers (`fresh`, `phone`, `mac`, `returning`, `elsewhere`),
each of which loads a product page up to twice, and produces an `Autopsy_Report`
with a verdict ("One price", "Prices differ", "Inconclusive" or "Couldn't
check"), the reason for that verdict, a per-persona summary, the baseline, the
differing personas, the blocked personas, the likely factors, the user-price
comparison and a fixed list of legitimate reasons prices can differ.

This spec covers pure logic only. It contains no Playwright runner, no
disclosure scanner, no Bedrock call, no storage, and no FastAPI. Everything
lives under `app/autopsy/` and is tested under `tests/autopsy/`. The verdict is
computed entirely by deterministic code; the LLM is reachable only as a
pluggable price-extraction fallback behind a `typing.Protocol`, and every test
supplies a fake implementation. No test makes a network call or imports
`boto3`/Bedrock.

The design is organized around six concerns, one Python module each:

| Module | Concern |
| --- | --- |
| `app/autopsy/money.py` | `Money` value type, ISO 4217 minor units, tolerance comparison, canonical formatting |
| `app/autopsy/normalize.py` | parse international price strings into `Money` |
| `app/autopsy/extract.py` | extract a price from an HTML string in a fixed order, with an `LLMFallback` protocol |
| `app/autopsy/engine.py` | validation, per-persona classification, baseline, verdict, factors, user-price match |
| `app/autopsy/report.py` | report dataclasses and JSON serialization |
| `app/autopsy/__init__.py` | package marker and public exports |

### Key design findings from research

- **Money as `Decimal`, never float.** Python's `decimal.Decimal` holds exact
  values and preserves significant digits, so `Decimal("1299.00")` keeps its two
  decimal places. `format(amount, "f")` renders fixed-point with no exponent and
  keeps trailing zeros, which the Formatter relies on. Comparisons use exact
  `Decimal` subtraction with no rounding or quantizing.
- **JSON without precision loss.** `json.loads(text, parse_float=Decimal,
  parse_int=Decimal)` reads numbers straight into `Decimal`, but the serializer
  writes every Money amount as a *string* (per Requirement 9.1) so the JSON text
  itself is unambiguous and the round-trip never passes through a float.
- **BeautifulSoup on the built-in parser.** JSON-LD lives in
  `<script type="application/ld+json">`; microdata uses `itemprop`/`content`
  attributes; OpenGraph uses `<meta property=... content=...>`. All three are
  reachable with `beautifulsoup4` running on Python's built-in `"html.parser"`
  backend, and `schema.org` confirms the machine-readable price sits in a
  `content=` attribute with `.` as the decimal point. BeautifulSoup gives
  tolerant parsing of real-world HTML and simple tag/attribute lookups. We use
  no other parser backend (no `lxml`, no `html5lib`), so the stack stays pure
  Python.
- **Pinned, pure-Python dependencies only.** `pytest==9.2.0`,
  `hypothesis==6.170.27` and `beautifulsoup4==4.15.0` support Python 3.12.
  Their transitive dependencies (`pluggy`, `iniconfig`, `packaging`,
  `sortedcontainers`, `attrs`, `soupsieve==4.1.4`, `typing-extensions`) are
  pure Python. No C extension is introduced.

## Architecture

```mermaid
flowchart TD
    subgraph inputs[Inputs from upstream ghost runner - out of scope]
      GR[list of Ghost_Result]
      UP[optional User_Price]
    end

    subgraph autopsy[app/autopsy]
      direction TB
      N[normalize.py<br/>parse price string to Money]
      M[money.py<br/>Money, minor units,<br/>tolerance compare, format]
      X[extract.py<br/>HTML to Money in fixed order<br/>+ LLMFallback Protocol]
      E[engine.py<br/>validate, classify, baseline,<br/>verdict, factors, user match]
      R[report.py<br/>dataclasses + JSON serializer]
    end

    GR --> E
    UP --> E
    X --> N
    N --> M
    E --> M
    E --> R
    R -->|to_dict / from_dict| JSON[(JSON-compatible dict)]

    LLM[[LLMFallback fake in tests /<br/>Bedrock in production - out of scope]] -. injected .-> X
```

Data flows in one direction. `extract.py` turns HTML into `Money` by calling
`normalize.py`, which depends on `money.py`. `engine.py` consumes already-built
`Ghost_Result` values (the runner, out of scope, is what calls `extract.py`),
classifies personas, and builds an `Autopsy_Report` from `report.py`.
`report.py` serializes to and from a JSON-compatible dict. `money.py` is the
leaf module everything else depends on and depends on nothing else in the
package.

### Project wiring

- `app/autopsy/__init__.py` exists (per the task context) and re-exports the
  public types. `app/` itself needs no `__init__.py`.
- Tests run from the repository root with `.venv/bin/python -m pytest -q`, which
  places the repo root on `sys.path`, so `import app.autopsy...` resolves.
- A root `pytest.ini` sets `testpaths = tests` so a bare `pytest` run collects
  only the test tree.

```ini
# pytest.ini (repository root)
[pytest]
testpaths = tests
```

Dependencies are pinned exactly in `requirements.txt` (pure Python only). The
direct dependencies are listed below; every transitive dependency
(`soupsieve==4.1.4`, `typing-extensions`, and the pytest/Hypothesis
dependencies) is also pinned to the exact version reported by `pip freeze`:

```text
beautifulsoup4==4.15.0
pytest==9.2.0
hypothesis==6.170.27
```

## Components and Interfaces

### `money.py`

```python
# ISO 4217 minor-unit table (extend as needed; default 2 when unlisted).
MINOR_UNITS: dict[str, int] = {"USD": 2, "EUR": 2, "GBP": 2, "JPY": 0, "INR": 2}
PRICE_TOLERANCE: Decimal = Decimal("0.01")

@dataclass(frozen=True)
class Money:
    amount: Decimal          # exact, finite; never float/int
    currency: str            # three uppercase ASCII letters (ISO 4217)
    def __post_init__(self) -> None: ...   # Req 13: validate type and finiteness

def minor_units(currency: str) -> int: ...          # Req 11.2/11.3
def amounts_equal(a: Money, b: Money) -> bool: ...   # Req 3: same currency and |a-b| <= 0.01
def format_money(m: Money) -> str: ...               # Req 11: Canonical_Price_String
```

- `Money.__post_init__` raises `TypeError` naming the received type when
  `amount` is not a `Decimal` (an `int` or `float` is rejected), and raises
  `ValueError` including the amount when the `Decimal` is NaN or infinite
  (`amount.is_nan() or amount.is_infinite()`). It also checks the currency is
  three uppercase ASCII letters. It never mutates `amount` (frozen dataclass,
  digits preserved — Requirement 13.1).
- `amounts_equal` returns `False` immediately when currencies differ
  (Requirement 3.3), otherwise returns `abs(a.amount - b.amount) <=
  PRICE_TOLERANCE`. No `quantize`, no rounding (Requirements 3.4, 3.5).
- `format_money` builds the `Canonical_Price_String`: the ISO code, one space,
  then `format(amount, "f")` padded on the right with zeros to at least
  `minor_units(currency)` decimal places, and never truncated when the amount
  has more places (Requirement 11.2, 11.3). It works from the string form, so
  no float ever appears.

### `normalize.py`

```python
@dataclass(frozen=True)
class ParseError(Exception):
    original: str
    reason: str

def normalize(text: str, currency_hint: str | None = None) -> Money: ...
```

`normalize` strips surrounding whitespace, non-breaking spaces (`\u00a0`) and
thin spaces (`\u2009`, `\u202f`); detects the currency from a leading/trailing
ISO code or one of the symbols `$ € £ ¥ ₹`; applies the separator rules below to
build a digit string; constructs the amount with `Decimal(digit_string)` (never
via float, Requirement 10.13); and returns `Money`. It raises `ParseError`
(including the original string) on no amount, unrecognized marker, negative
amount, or a missing currency when no hint is available.

**Separator decision (Requirements 10.5-10.8):**

| Input shape | Decimal separator | Rationale |
| --- | --- | --- |
| both `.` and `,` present | the one whose last occurrence is rightmost; the other is grouping | Req 10.5 |
| one separator, once, followed by exactly 3 digits | none (that separator is grouping) | Req 10.6 |
| one separator, once, followed by 1, 2, or >3 digits | that separator is decimal | Req 10.7 |
| one separator, more than once | none (grouping) | Req 10.8 |
| both present but neither last-occurrence is rightmost | `ParseError` (defensive guard) | Req 10.15 |

Currency resolution order: explicit ISO code in the string wins; then a
recognized symbol (`$`→USD unless a hint overrides a bare `$`, per Req 10.9);
then the `currency_hint`; else `ParseError` (Req 10.11). A bare `$` with no code
and no hint is USD (Req 8 assumption; Req 10.4).

### `extract.py`

```python
class LLMFallback(typing.Protocol):
    def extract_price(self, visible_text: str) -> tuple[str, str | None] | None:
        """Return (price_string, optional_currency_code) or None."""

@dataclass(frozen=True)
class ExtractionResult:
    money: Money | None
    method: Literal["json_ld", "microdata", "opengraph", "llm"] | None
    error: str | None = None

def extract_price(html: str, llm: LLMFallback | None = None) -> ExtractionResult: ...
```

`extract_price` tries methods strictly in order and returns on the first success
(Requirement 12.11), recording the `Extraction_Method`:

1. **JSON-LD** — collect every `<script type="application/ld+json">` body,
   `json.loads` each (skipping scripts with invalid JSON, Req 12.8), walk
   `@graph` arrays and object graphs for a `Product` with `offers`, take the
   first `Offer` that has both `price` and `priceCurrency`, and normalize
   (`currency_hint` = `priceCurrency`). On a parse failure, continue
   (Req 12.9).
2. **Microdata** — find an element with `itemprop="price"`, read its `content`
   attribute or else its text, with the currency from an `itemprop="priceCurrency"`
   element's `content`/text (Req 12.3).
3. **OpenGraph** — find a `<meta>` with `property` (or `name`)
   `product:price:amount` or `og:price:amount`, with currency from the matching
   `...:currency` meta (Req 12.4).
4. **LLM fallback** — only if 1-3 found nothing and `llm is not None`: pass the
   first 20,000 characters of `Visible_Text` to `llm.extract_price`
   (Req 12.5); normalize the returned candidate using the returned currency as
   the hint (Req 12.6). If the fallback raises, returns `None`, or returns an
   unparseable candidate, return a not-found `ExtractionResult` whose `error`
   gives the reason (Req 12.10). If no fallback is configured, return a
   not-found result (Req 12.7).

HTML parsing builds one `BeautifulSoup(html, "html.parser")` object (the
built-in backend; no `lxml` or `html5lib`) and uses it to collect JSON-LD
script bodies (`soup.find_all("script", type="application/ld+json")`),
`itemprop`/`content` attributes and `meta` tags. A helper produces
`Visible_Text` from a separate soup of the same HTML: it calls `decompose()` on
every `script`, `style` and `noscript` element, then takes
`soup.get_text(" ")` and collapses runs of whitespace to a single space with
leading and trailing whitespace stripped. No network access
(Requirement 12.13). The `LLMFallback` is passed
in as an argument so tests inject a fake (Requirement 12.12).

### `engine.py`

```python
Persona = Literal["fresh", "phone", "mac", "returning", "elsewhere"]
PERSONA_ORDER: tuple[Persona, ...] = ("fresh", "phone", "mac", "returning", "elsewhere")
RunStatus = Literal["priced", "no_price", "blocked", "error"]

def build_report(results: list[GhostResult],
                 user_price: Money | None = None) -> AutopsyReport: ...
```

`build_report` is the single entry point. It (1) validates input (Requirement 1),
(2) classifies each persona (Requirement 2), (3) computes the verdict by fixed
precedence (Requirement 4), (4) chooses the baseline and differing personas
(Requirement 5), (5) derives likely factors (Requirement 6), (6) compares the
user price (Requirement 7), and (7) assembles an `AutopsyReport`
(Requirement 8). The function is a pure transformation: given the same inputs it
returns equal reports, and it sorts/groups by `PERSONA_ORDER` so any reordering
of the input list yields an identical report (Requirements 4.8, 4.9).

**Verdict precedence** (first match wins, each rule's conditions exclude the
earlier ones so exactly one matches — Requirement 4 and the Assumptions):

1. no Priced run and at least one Blocked → "Couldn't check" / `blocked`
2. no Priced run and none Blocked → "Couldn't check" / `no_price_found`
3. ≥1 Priced and Currency_Set has >1 code → "Inconclusive" / `mixed_currencies`
4. ≥1 Priced, one currency, ≥1 Inconsistent_Persona → "Inconclusive" / `inconsistent_persona`
5. ≥1 Priced, one currency, no Inconsistent, <2 Consistent → "Inconclusive" / `too_few_personas`
6. one currency, no Inconsistent, ≥2 Consistent, Differing not empty → "Prices differ" / `prices_differ`
7. otherwise → "One price" / `one_price`

Blocked runs change the verdict only by making a persona unconfirmed and, when
no run is priced, by distinguishing `blocked` from `no_price_found`; with at
least one priced run, replacing every blocked run with a `no_price` run of the
same persona/run yields the same verdict (Requirement 4.13).

### `report.py`

```python
@dataclass(frozen=True)
class RunSummary:
    run: int                 # 1 or 2
    status: RunStatus
    money: Money | None
    method: str | None = None

@dataclass(frozen=True)
class PersonaSummary:
    persona: Persona
    classification: Literal["consistent", "inconsistent", "unconfirmed"]
    runs: tuple[RunSummary, RunSummary]
    consensus_price: Money | None   # present only when consistent

@dataclass(frozen=True)
class AutopsyReport:
    verdict: Literal["One price", "Prices differ", "Inconclusive", "Couldn't check"]
    verdict_reason: Literal["blocked", "no_price_found", "mixed_currencies",
                            "inconsistent_persona", "too_few_personas",
                            "prices_differ", "one_price"]
    personas: tuple[PersonaSummary, ...]      # length 5, PERSONA_ORDER
    baseline: Money | None
    differing_personas: tuple[Persona, ...]
    blocked_personas: tuple[Persona, ...]
    likely_factors: tuple[str, ...]
    user_price_match: Literal["matches", "differs", "not_provided", "unavailable"]
    legitimate_reasons: tuple[str, ...]

def to_dict(report: AutopsyReport) -> dict: ...
def from_dict(data: dict) -> AutopsyReport: ...
```

`to_dict` writes every Money amount as a string from its `Decimal`
(Requirement 9.1), omits `consensus_price` for non-consistent personas
(Requirement 9.5) and `method` for runs that carry none (Requirement 9.8), and
writes `differing_personas`, `blocked_personas` and `likely_factors` as ordered
JSON arrays (Requirement 9.6). `from_dict` validates required fields and
Glossary-bound values, raising a validation error that names the offending field
(Requirement 9.4). Together they satisfy the JSON round-trip (Requirement 9.3).

## Data Models

```mermaid
classDiagram
    class Money {
      +Decimal amount
      +str currency
    }
    class GhostResult {
      +Persona persona
      +int run
      +RunStatus status
      +Money money
      +str method
      +str error
    }
    class PersonaSummary {
      +Persona persona
      +str classification
      +Money consensus_price
    }
    class AutopsyReport {
      +str verdict
      +str verdict_reason
      +Money baseline
      +tuple differing_personas
      +tuple blocked_personas
      +tuple likely_factors
      +str user_price_match
      +tuple legitimate_reasons
    }
    GhostResult --> Money
    PersonaSummary --> Money
    AutopsyReport --> PersonaSummary
    AutopsyReport --> Money
```

- All dataclasses are `frozen=True` so reports are immutable and hashable where
  needed, and deterministic equality works for the round-trip property.
- `GhostResult` is the input type (built by the out-of-scope runner). `money`
  is present only when `status == "priced"`; `method` is present only on a
  priced result; `error` is optional on any result.
- Fixed ordering is enforced by `PERSONA_ORDER` wherever personas are listed
  (persona summaries, differing personas, blocked personas).
- `legitimate_reasons` is the constant tuple `("location-based tax or
  shipping", "stock levels", "A/B tests", "time of day")` (Requirement 8.2).

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all
valid executions of a system — essentially, a formal statement about what the
system should do. Properties serve as the bridge between human-readable
specifications and machine-verifiable correctness guarantees.*

These properties are implemented with **Hypothesis** (`hypothesis==6.170.27`),
each configured for at least 100 iterations
(`@settings(max_examples=100)`) and tagged with a comment referencing this
design:
`# Feature: price-autopsy, Property N: <text>`.

Shared Hypothesis strategies (defined once in `tests/autopsy/strategies.py`):

- `currencies()` — sampled from `{"USD", "EUR", "GBP", "JPY", "INR"}`.
- `amounts()` — `st.decimals(min_value=0, max_value=10**9, allow_nan=False,
  allow_infinity=False, places=st.integers(0, 4))` built as `Decimal`, never
  float.
- `moneys()` — `st.builds(Money, amounts(), currencies())`.
- `ghost_results()` / `result_lists()` — build one or two runs per persona with
  a chosen `RunStatus`, money for priced runs, optional methods; subsets of
  personas may be missing (treated as no-price per Requirement 1.7).
- `price_strings()` — compose a currency marker (symbol, leading or trailing
  ISO code) with an integer part, optional grouping, and a decimal part, so the
  expected `Money` is known by construction.

### Property 1: Identical prices give "One price"

*For all* single-currency amounts `a`, when every one of the five personas has
two priced runs all equal to `Money(a, c)`, the report's verdict is exactly
"One price" and the verdict reason is `one_price`.
**Validates: Requirements 4.6, 4.10**
*Strategy:* draw one `Money`; build 10 priced runs all equal to it; assert the
verdict.

### Property 2: Report is independent of result order

*For all* valid result lists and optional user prices, `build_report` of any
permutation of the list produces a report equal to the report of the original
list.
**Validates: Requirements 4.8, 4.9**
*Strategy:* draw a `result_lists()` value and a permutation (`st.permutations`);
assert the two reports are equal.

### Property 3: Normalization is idempotent

*For all* price strings the Normalizer parses successfully,
`normalize(format_money(normalize(s)))` equals `normalize(s)` (same currency,
numerically equal `Decimal`).
**Validates: Requirements 10.14, 11.5**
*Strategy:* draw `price_strings()`; parse once, format, parse again; assert
equality within exact `Decimal` comparison.

### Property 4: Format then parse round-trips Money

*For all* valid `Money` values, `normalize(format_money(m))` yields the same
currency code and a numerically equal `Decimal` amount.
**Validates: Requirements 11.4, 10.13, 13.1**
*Strategy:* draw `moneys()`; format then parse; assert currency equality and
`result.amount == m.amount`.

### Property 5: A lone inconsistent persona never gives "Prices differ"

*For all* result lists in which at least one persona is inconsistent and every
other persona is consistent or unconfirmed, the verdict is never "Prices
differ" (it is "Inconclusive" with reason `inconsistent_persona`).
**Validates: Requirements 4.3, 4.11**
*Strategy:* build one persona with two differing single-currency priced runs;
fill the rest with consistent or unconfirmed personas; assert
`verdict != "Prices differ"`.

### Property 6: Report JSON round-trip

*For all* reports produced by `build_report`, `from_dict(json.loads(
json.dumps(to_dict(report))))` equals the original report, with every Money
amount carried as a string (no float).
**Validates: Requirements 9.1, 9.3**
*Strategy:* draw `result_lists()`, build a report, serialize to a dict, dump to
JSON text and reload with `parse_float=Decimal`, deserialize; assert equality.

### Property 7: Verdict is always one of the four strings

*For all* valid result lists and optional user prices, the verdict is exactly
one of "One price", "Prices differ", "Inconclusive", "Couldn't check", and the
verdict reason is one of the seven defined codes.
**Validates: Requirements 4.7, 8.3**
*Strategy:* draw `result_lists()`; assert membership in the fixed sets.

### Property 8: Tolerance is symmetric and respects the exact boundary

*For all* same-currency `Money` pairs, `amounts_equal(a, b) ==
amounts_equal(b, a)`, and equality holds exactly when the exact `Decimal`
difference is `<= Decimal("0.01")` (no rounding or quantizing). In particular
`amounts_equal` is true for a difference of exactly `0.010` and false for
`0.011`.
**Validates: Requirements 3.1, 3.2, 3.4, 3.5, 3.6, 3.7**
*Strategy:* draw a base `Money` and a `Decimal` delta spanning both sides of
`0.01`; assert symmetry and the boundary; include the explicit
`10.004 / 10.014` and `10.00 / 10.011` examples as `@example` cases.

### Property 9: Mixed currencies never give "One price" or "Prices differ"

*For all* result lists whose priced runs span more than one currency code, the
verdict is "Inconclusive" with reason `mixed_currencies`, and is therefore never
"One price" or "Prices differ".
**Validates: Requirements 4.12, 3.3, 4.14**
*Strategy:* build priced runs using at least two distinct currencies; assert
verdict and reason.

### Property 10: Blocked runs change the verdict only when no run is priced

*For all* result lists with at least one priced run, replacing every blocked run
with a `no_price` run of the same persona and run number yields a report with
the same verdict and verdict reason.
**Validates: Requirements 4.13, 2.10**
*Strategy:* draw a list containing blocked and priced runs; build two reports,
one with blocked runs rewritten to `no_price`; assert equal verdict/reason.

### Property 11: Likely factors are empty unless the verdict is "Prices differ"

*For all* valid result lists, when the verdict is not "Prices differ"
`likely_factors` is empty; when it is "Prices differ" and the fresh persona is
consistent, `likely_factors` holds the distinct factor categories of the
differing personas in the order `device`, `history`, `location`; when it is
"Prices differ" and fresh is not consistent, it is exactly `["unknown"]`.
**Validates: Requirements 6.1, 6.5, 6.6**
*Strategy:* draw `result_lists()`; branch the assertion on the resulting
verdict and fresh persona's classification.

### Property 12: User price never changes the verdict

*For all* valid result lists and optional user prices, the verdict and verdict
reason are the same whether or not a user price is supplied.
**Validates: Requirements 7.5, 4.9**
*Strategy:* draw a list and a user price; compare `build_report(list)` with
`build_report(list, user_price)` on verdict and reason.

### Property 13: Extraction honors method precedence and lazy fallback

*For all* HTML inputs, `extract_price` returns the price from the earliest
present method in the order JSON-LD, microdata, OpenGraph, LLM, and when an
earlier method yields a price the injected fake `LLMFallback` records zero
calls; the fallback is called at most once and only when no structured method
yields a price.
**Validates: Requirements 12.5, 12.6, 12.11, 12.12**
*Strategy:* draw a subset of present methods (each with a known price) and
assemble HTML; inject a call-recording fake fallback; assert the returned
method equals the earliest present one and the fallback's call count is 0 when
any structured method is present, ≤1 otherwise.

### Reflection on redundancy

The initial prework identified candidate properties for nearly every acceptance
criterion. The following consolidations were applied to remove redundancy:

- "adding identical prices gives one price" (4.6) and "all-equal input gives one
  price" (4.10) are one property (Property 1).
- order-independence (4.8) and determinism on repeat (4.9) are the same
  observable behavior and are combined (Property 2); the user-price half of 4.9
  is also exercised by Property 12.
- the two round-trip statements for normalization idempotence (10.14) and
  format-stability (11.5) are distinct enough to keep separate (Properties 3 and
  4): Property 3 starts from a string, Property 4 starts from a `Money`.
- the many tolerance criteria (3.1, 3.2, 3.4-3.7) all describe one comparison
  relation and collapse into Property 8, with the fixed worked examples added as
  `@example` cases rather than separate tests.
- per-persona classification detail (2.1-2.4) is exercised indirectly by the
  verdict properties and directly by example-based unit tests, so it is not
  given its own property to avoid restating the engine's own logic.

## Error Handling

- **Input validation (Requirement 1).** `build_report` raises a dedicated
  `ValidationError(ValueError)` subclass before any computation. Each message
  names the offending persona id and, where relevant, the run number: unknown
  persona, run number other than 1 or 2, duplicate persona/run pair, a priced
  result with no money, money with a negative amount or a non-`AAA` currency, an
  unknown extraction method, or an extraction method on a non-priced result. A
  missing persona/run is not an error; it is treated as a no-price run
  (Requirement 1.7).
- **Money construction (Requirement 13).** `Money.__post_init__` raises
  `TypeError` (naming the received type) for non-`Decimal` amounts and
  `ValueError` (including the amount) for NaN or infinite amounts.
- **Price parsing (Requirement 10).** `normalize` raises `ParseError` carrying
  the original string for: no amount, unrecognized currency marker, negative
  amount, missing currency with no hint, and the defensive both-separators guard
  (10.15).
- **Extraction (Requirement 12).** `extract_price` never raises for malformed
  HTML or a failing fallback; it skips invalid JSON-LD scripts, falls through on
  unparseable structured prices, and returns a not-found `ExtractionResult` whose
  `error` records the reason (including a fallback that raised, returned nothing,
  or returned an unparseable candidate).
- **Serialization (Requirement 9.4).** `from_dict` raises a validation error
  naming any missing required field or any value outside the Glossary-defined
  set.

## Testing Strategy

Tests live under `tests/autopsy/` mirroring `app/autopsy/`
(`test_money.py`, `test_normalize.py`, `test_extract.py`, `test_engine.py`,
`test_report.py`), with shared Hypothesis strategies in
`tests/autopsy/strategies.py`. Tests run from the repo root via
`.venv/bin/python -m pytest -q`; `pytest.ini` sets `testpaths = tests`. All
ghost-code tests use synthetic HTML and fakes — never a real site and never a
network call (per tech steering).

**Property-based tests (Hypothesis).** The thirteen properties above are each
implemented by a *single* property test at `max_examples >= 100`, tagged with
`# Feature: price-autopsy, Property N: ...`. Hypothesis is the chosen library;
property tests are not hand-rolled. PBT is appropriate here because the module
is pure input/output logic over a large space — a parser/formatter, exact
decimal comparison, and a deterministic verdict function — exactly the
round-trip, idempotence, invariant and metamorphic shapes PBT targets.

**The `LLMFallback` fake.** Extraction tests inject a fake implementing the
`LLMFallback` Protocol that records how many times it was called and returns a
scripted `(price_string, currency)` or `None`. This verifies lazy invocation
(Property 13) and the not-found/error paths (Requirement 12.10) with no network
and no Bedrock import.

**Example-based unit tests** cover concrete cases and edge conditions that are
clearer as examples than as properties:

- Normalizer worked examples: `"$1,299.00"`→USD 1299.00, `"1.299,00 €"`→EUR
  1299.00, `"USD 12"`→USD 12, bare `$` as USD, NBSP/thin-space trimming, and
  each separator rule (Requirements 10.1-10.12).
- Formatter padding: `JPY 1200` (0 minor units), `USD 1299.00`, and an amount
  with more places than the currency defines (Requirements 11.1-11.3).
- Extractor method cases: a JSON-LD `@graph` with an `offers` list, microdata
  `content` vs text, OpenGraph `product:price:*` and `og:price:*`, invalid
  JSON-LD skipped, and the LLM path (Requirements 12.1-12.10).
- Verdict precedence table: one representative input per rule
  (`blocked`, `no_price_found`, `mixed_currencies`, `inconsistent_persona`,
  `too_few_personas`, `prices_differ`, `one_price`), plus the specific
  `Likely_Factors` cases in Requirements 6.2-6.4 and the user-price-match cases
  in Requirements 7.1-7.4.
- Serializer cases: omission of `consensus_price` for non-consistent personas
  and of `method` for runs without one, and a `from_dict` validation failure
  naming a missing field (Requirements 9.4, 9.5, 9.8).

Together the property tests guarantee universal behavior across the input space
while the example tests pin the concrete contract points and edge cases.
