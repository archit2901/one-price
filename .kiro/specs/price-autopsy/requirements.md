# Requirements Document

## Introduction

Price Autopsy is the core logic of One Price. Price Autopsy takes the results of the five ghost shoppers (fresh, phone, mac, returning, elsewhere), each of which loads a product page twice, and computes a verdict: "One price", "Prices differ", "Inconclusive" or "Couldn't check". Price Autopsy also reports which personas saw a different price, which personas were blocked, the likely factors behind a difference (device, history, location or unknown), and whether a price the user reported matches what the fresh ghost saw.

This spec also covers the building blocks the comparison depends on: an exact Money type, extracting a price from a page's HTML in a fixed order (JSON-LD, microdata, OpenGraph, then a pluggable LLM fallback), and normalizing price strings such as "$1,299.00", "1.299,00 €" and "USD 12" into an exact decimal amount plus an ISO 4217 currency code.

All code lives in `app/autopsy/` and all tests in `tests/autopsy/` (pytest and Hypothesis). The verdict is computed by deterministic code only. The LLM fallback is an interface that tests replace with a mock; this spec makes no real Bedrock calls.

Out of scope for this spec: the Playwright runner, the disclosure scanner, the Bedrock explanation, storage of checks, the HTTP API and the UI.

### Assumptions

The following decisions are not fixed by the steering documents. Each one is stated here so the user can confirm or change it. Items marked "decided by the user" have been confirmed.

1. **Verdict precedence (decided by the user)**: the Autopsy_Engine applies the verdict rules in this order, and the first rule that matches wins:
   1. No Priced run: "Couldn't check" (`blocked` or `no_price_found`).
   2. More than one currency code among the Priced runs: "Inconclusive" (`mixed_currencies`).
   3. At least one Inconsistent_Persona: "Inconclusive" (`inconsistent_persona`).
   4. Fewer than 2 Consistent_Personas: "Inconclusive" (`too_few_personas`).
   5. Differing_Personas not empty: "Prices differ" (`prices_differ`).
   6. Otherwise: "One price" (`one_price`).

   As a result, any Inconsistent_Persona makes the verdict "Inconclusive", even when two other personas consistently differ. Requirement 4 writes each rule with conditions that exclude the earlier rules, so exactly one rule matches any input.
2. **Partial blocks (decided by the user)**: a Blocked run does not by itself force "Couldn't check". The verdict is computed from the Priced runs and the Consistent_Personas, and the Autopsy_Report lists every Persona with a Blocked run in Blocked_Personas. The ghost-guardrails rule "If a site blocks us, report Couldn't check and stop. Never retry around a block." is read as a rule for the runner: the runner never retries around a block. A check in which no ghost got a price is still "Couldn't check".
3. **Too few ghosts**: fewer than 2 Consistent_Personas makes the verdict "Inconclusive".
4. **Persona with one usable run**: a persona with fewer than two Priced runs is an Unconfirmed_Persona. This includes a persona with one Blocked run and one Priced run. An Unconfirmed_Persona is excluded from the comparison and does not by itself cause "Inconclusive".
5. **Different currencies (decided by the user)**: Price Autopsy never converts currencies. Two prices in different currencies are never equal, and a check whose Priced runs report more than one currency code is "Inconclusive" with Verdict_Reason `mixed_currencies`. This applies whether the currencies differ within one persona or across personas.
6. **Baseline**: differences are measured against the fresh persona when the fresh persona is consistent. Otherwise the baseline is the price shared by the most Consistent_Personas. The currency tie-break only matters in reports whose verdict is already "Inconclusive" because of mixed currencies.
7. **Likely factors (decided by the user)**: Likely_Factors is a list. When the verdict is "Prices differ" and the fresh persona is consistent, the list holds each Factor_Category covered by the Differing_Personas exactly once, in the order device, history, location. When the verdict is "Prices differ" and the fresh persona is not consistent, the list is [unknown], because there is no clean baseline to attribute the difference to. For any other verdict the list is empty.
8. **Bare "$"**: a "$" sign with no ISO code and no currency hint is read as USD.
9. **Ambiguous separators**: when a price string contains only one kind of separator, used exactly once and followed by exactly three digits (for example "1,299" or "1.299"), the separator is read as a thousands separator.

## Glossary

- **Autopsy_Engine**: The deterministic component in `app/autopsy/` that turns a list of Ghost_Results and an optional User_Price into an Autopsy_Report.
- **Extractor**: The component in `app/autopsy/` that finds a product price in a page's HTML.
- **Normalizer**: The component in `app/autopsy/` that parses a price string into Money.
- **Formatter**: The component in `app/autopsy/` that prints Money as a Canonical_Price_String.
- **Report_Serializer**: The component in `app/autopsy/` that converts an Autopsy_Report to and from a JSON-compatible dictionary.
- **Money_Type**: The value type in `app/autopsy/` that holds Money and checks the amount when a Money value is constructed.
- **LLM_Fallback**: A pluggable interface that receives Visible_Text and returns a candidate price string and an optional currency code, or no candidate. Production code may back the LLM_Fallback with Bedrock; tests inject a mock.
- **Money**: A pair of an amount stored as a finite Python `Decimal` and a three-letter ISO 4217 currency code. Money never holds a float.
- **Canonical_Price_String**: The Formatter's output: the ISO 4217 code, one space, then the amount with "." as the decimal separator, no grouping separators, and at least the currency's Minor_Unit_Digits after the decimal point (for example "USD 1299.00", "JPY 1200").
- **Minor_Unit_Digits**: The number of decimal places ISO 4217 defines for a currency (2 for USD, EUR and GBP; 0 for JPY).
- **Price_Tolerance**: 0.01 of the currency's major unit. Two Money values are equal when the currencies match and the absolute difference of the exact amounts is less than or equal to 0.01.
- **Persona**: One of the five ghost shopper identities: `fresh`, `phone`, `mac`, `returning`, `elsewhere`.
- **Run**: One page load by one Persona, numbered 1 or 2.
- **Ghost_Result**: The outcome of one Run: persona id, run number, a Run_Status, and Money when the Run_Status is Priced. A Priced Ghost_Result may also carry the Extraction_Method that found the price. Any Ghost_Result may also carry an error message.
- **Run_Status**: One of `priced` (a price was found), `no_price` (the page loaded but no price was found), `blocked` (the site blocked the automated browser) or `error` (the run failed for another reason, such as a timeout).
- **Priced**: A Ghost_Result whose Run_Status is `priced`.
- **Blocked**: A Ghost_Result whose Run_Status is `blocked`.
- **Currency_Set**: The set of distinct currency codes in the Money of all Priced Ghost_Results, across all Personas.
- **Consistent_Persona**: A Persona with two Priced runs whose prices are equal within Price_Tolerance.
- **Inconsistent_Persona**: A Persona with two Priced runs whose prices are not equal within Price_Tolerance.
- **Unconfirmed_Persona**: A Persona with fewer than two Priced runs.
- **Blocked_Personas**: The list of Personas that have at least one Blocked run, in the fixed order fresh, phone, mac, returning, elsewhere.
- **Consensus_Price**: For a Consistent_Persona, the lower of the two run prices.
- **Baseline**: The reference price for the comparison. The Baseline is the fresh Persona's Consensus_Price when the fresh Persona is a Consistent_Persona. Otherwise the Baseline is the Consensus_Price that is equal (within Price_Tolerance) to the Consensus_Prices of the largest number of Consistent_Personas, with ties broken by the alphabetically first currency code and then by the lowest amount.
- **Differing_Personas**: The Consistent_Personas whose Consensus_Price is not equal to the Baseline within Price_Tolerance, listed in the fixed order fresh, phone, mac, returning, elsewhere.
- **Factor_Category**: The Persona difference that a Differing_Persona represents: `device` for phone and mac, `history` for returning, and `location` for elsewhere.
- **Likely_Factors**: An ordered list describing which Persona differences most plausibly explain a price difference. Each entry is `device`, `history`, `location` or `unknown`. The list is empty, or is [unknown], or holds distinct Factor_Category values in the order device, history, location.
- **User_Price**: An optional Money value that the user reports having seen.
- **User_Price_Match**: One of `matches`, `differs`, `not_provided` or `unavailable`, describing how the User_Price compares to the fresh Persona's Consensus_Price.
- **Verdict**: One of the exact strings "One price", "Prices differ", "Inconclusive" or "Couldn't check".
- **Verdict_Reason**: A machine-readable code that explains which rule produced the Verdict: `blocked`, `no_price_found`, `mixed_currencies`, `inconsistent_persona`, `too_few_personas`, `prices_differ` or `one_price`.
- **Autopsy_Report**: The Autopsy_Engine's output: the Verdict, the Verdict_Reason, a per-Persona summary, the Baseline, the Differing_Personas, the Blocked_Personas, the Likely_Factors, the User_Price_Match and the Legitimate_Reasons list.
- **Legitimate_Reasons**: The fixed list of ordinary reasons prices can differ: location-based tax or shipping, stock levels, A/B tests and time of day.
- **Extraction_Method**: The method that found a price: `json_ld`, `microdata`, `opengraph` or `llm`.
- **Extraction_Result**: The Extractor's output: Money and the Extraction_Method, or a not-found outcome with an optional error message.
- **Visible_Text**: The text content of a page's HTML with `script`, `style` and `noscript` elements removed and runs of whitespace collapsed to single spaces.

## Requirements

### Requirement 1: Validate Ghost Results

**User Story:** As a developer wiring the ghost runner to the autopsy, I want malformed input rejected with a clear error, so that a bug upstream cannot silently produce a wrong verdict.

#### Acceptance Criteria

1. WHEN the Autopsy_Engine receives a list of Ghost_Results in which every persona id is a Persona and every run number is 1 or 2, THE Autopsy_Engine SHALL accept the list.
2. IF a Ghost_Result has a persona id that is not a Persona, THEN THE Autopsy_Engine SHALL raise a validation error that names the persona id.
3. IF a Ghost_Result has a run number other than 1 or 2, THEN THE Autopsy_Engine SHALL raise a validation error that names the persona id and run number.
4. IF two Ghost_Results share the same persona id and run number, THEN THE Autopsy_Engine SHALL raise a validation error that names the duplicated persona id and run number.
5. IF a Priced Ghost_Result has no Money, THEN THE Autopsy_Engine SHALL raise a validation error that names the persona id and run number.
6. IF a Ghost_Result's Money has an amount below zero or a currency code that is not three uppercase letters, THEN THE Autopsy_Engine SHALL raise a validation error that names the persona id and run number.
7. WHEN the Autopsy_Engine receives a list with no Ghost_Result for some Persona and run number, THE Autopsy_Engine SHALL treat the missing run as a run with no price.
8. IF a Ghost_Result carries an Extraction_Method that is not `json_ld`, `microdata`, `opengraph` or `llm`, THEN THE Autopsy_Engine SHALL raise a validation error that names the persona id and run number.
9. IF a Ghost_Result that is not Priced carries an Extraction_Method, THEN THE Autopsy_Engine SHALL raise a validation error that names the persona id and run number.

### Requirement 2: Classify Each Persona

**User Story:** As a shopper, I want each ghost to load the page twice and only trust a ghost whose two loads agree, so that random noise is not reported as personalized pricing.

#### Acceptance Criteria

1. WHEN a Persona has two Priced runs whose prices are equal within Price_Tolerance, THE Autopsy_Engine SHALL classify the Persona as a Consistent_Persona with a Consensus_Price equal to the lower of the two run prices.
2. WHEN a Persona has two Priced runs whose prices are not equal within Price_Tolerance, THE Autopsy_Engine SHALL classify the Persona as an Inconsistent_Persona.
3. WHEN a Persona has fewer than two Priced runs, THE Autopsy_Engine SHALL classify the Persona as an Unconfirmed_Persona.
4. WHEN two Priced runs of the same Persona report different currency codes, THE Autopsy_Engine SHALL classify the Persona as an Inconsistent_Persona.
5. THE Autopsy_Engine SHALL include in the Autopsy_Report, for each of the five Personas, the classification, the Consensus_Price (for a Consistent_Persona) and the Run_Status and Money of each run.
6. WHEN a Persona is an Inconsistent_Persona or an Unconfirmed_Persona, THE Autopsy_Engine SHALL omit the Consensus_Price from that Persona's summary in the Autopsy_Report instead of including a placeholder value.
7. WHEN a Priced Ghost_Result carries an Extraction_Method, THE Autopsy_Engine SHALL include that Extraction_Method in the run's entry of the Persona's summary in the Autopsy_Report.
8. THE Autopsy_Engine SHALL include in the Autopsy_Report a Blocked_Personas list that holds every Persona with at least one Blocked run, in the order fresh, phone, mac, returning, elsewhere.
9. WHEN no Ghost_Result is Blocked, THE Autopsy_Engine SHALL report an empty Blocked_Personas list.
10. WHEN a Persona has one Blocked run and one Priced run, THE Autopsy_Engine SHALL classify the Persona as an Unconfirmed_Persona.

### Requirement 3: Compare Prices Within Tolerance

**User Story:** As a shopper, I want prices that differ by a cent or less treated as the same price, so that rounding does not trigger a false alarm.

#### Acceptance Criteria

1. WHEN two Money values have the same currency code and amounts whose absolute difference is less than or equal to 0.01, THE Autopsy_Engine SHALL treat the two Money values as equal.
2. WHEN two Money values have the same currency code and amounts whose absolute difference is greater than 0.01, THE Autopsy_Engine SHALL treat the two Money values as not equal.
3. WHEN two Money values have different currency codes, THE Autopsy_Engine SHALL treat the two Money values as not equal.
4. THE Autopsy_Engine SHALL perform every price comparison with `Decimal` arithmetic.
5. THE Autopsy_Engine SHALL compare the exact `Decimal` amounts as given, without rounding or quantizing either amount before comparing.
6. WHEN the Autopsy_Engine compares USD 10.004 with USD 10.014, THE Autopsy_Engine SHALL treat the two Money values as equal, because the exact difference is 0.010.
7. WHEN the Autopsy_Engine compares USD 10.00 with USD 10.011, THE Autopsy_Engine SHALL treat the two Money values as not equal, because the exact difference is 0.011.

### Requirement 4: Compute the Verdict

**User Story:** As a journalist, I want a verdict computed by fixed rules with a clear precedence, so that I can explain exactly why the tool reached it.

#### Acceptance Criteria

1. IF no Ghost_Result is Priced and at least one Ghost_Result is Blocked, THEN THE Autopsy_Engine SHALL set the Verdict to "Couldn't check" and the Verdict_Reason to `blocked`.
2. IF no Ghost_Result is Priced and no Ghost_Result is Blocked, THEN THE Autopsy_Engine SHALL set the Verdict to "Couldn't check" and the Verdict_Reason to `no_price_found`.
3. IF at least one Ghost_Result is Priced, the Currency_Set holds exactly one currency code and at least one Persona is an Inconsistent_Persona, THEN THE Autopsy_Engine SHALL set the Verdict to "Inconclusive" and the Verdict_Reason to `inconsistent_persona`.
4. IF at least one Ghost_Result is Priced, the Currency_Set holds exactly one currency code, no Persona is an Inconsistent_Persona and fewer than 2 Personas are Consistent_Personas, THEN THE Autopsy_Engine SHALL set the Verdict to "Inconclusive" and the Verdict_Reason to `too_few_personas`.
5. WHEN the Currency_Set holds exactly one currency code, no Persona is an Inconsistent_Persona, at least 2 Personas are Consistent_Personas and the Differing_Personas list is not empty, THE Autopsy_Engine SHALL set the Verdict to "Prices differ" and the Verdict_Reason to `prices_differ`.
6. WHEN the Currency_Set holds exactly one currency code, no Persona is an Inconsistent_Persona, at least 2 Personas are Consistent_Personas and the Differing_Personas list is empty, THE Autopsy_Engine SHALL set the Verdict to "One price" and the Verdict_Reason to `one_price`.
7. THE Autopsy_Engine SHALL produce a Verdict that is exactly one of the strings "One price", "Prices differ", "Inconclusive" or "Couldn't check".
8. THE Autopsy_Engine SHALL produce the same Autopsy_Report for any reordering of the same list of Ghost_Results.
9. WHEN the Autopsy_Engine receives the same Ghost_Results and the same User_Price twice, THE Autopsy_Engine SHALL produce equal Autopsy_Reports.
10. WHEN every Persona has two Priced runs and every run price is equal to one Money value, THE Autopsy_Engine SHALL set the Verdict to "One price".
11. WHEN exactly one Persona is an Inconsistent_Persona and every other Persona is a Consistent_Persona or an Unconfirmed_Persona, THE Autopsy_Engine SHALL set a Verdict other than "Prices differ".
12. IF at least one Ghost_Result is Priced and the Currency_Set holds more than one currency code, THEN THE Autopsy_Engine SHALL set the Verdict to "Inconclusive" and the Verdict_Reason to `mixed_currencies`.
13. WHEN at least one Ghost_Result is Priced, THE Autopsy_Engine SHALL set the same Verdict and Verdict_Reason as the Autopsy_Engine sets for the same list with every Blocked Ghost_Result replaced by a `no_price` Ghost_Result for the same persona id and run number.
14. THE Autopsy_Engine SHALL compare prices only in their reported currencies, without converting any amount to another currency.

### Requirement 5: Identify the Baseline and the Differing Personas

**User Story:** As a shopper, I want to see which ghosts saw a different price from the ordinary visitor, so that I know which part of my identity might matter.

#### Acceptance Criteria

1. WHILE the fresh Persona is a Consistent_Persona, THE Autopsy_Engine SHALL use the fresh Persona's Consensus_Price as the Baseline.
2. WHILE the fresh Persona is not a Consistent_Persona and at least one Persona is a Consistent_Persona, THE Autopsy_Engine SHALL use as the Baseline the Consensus_Price that is equal within Price_Tolerance to the Consensus_Prices of the largest number of Consistent_Personas, breaking ties by the alphabetically first currency code and then by the lowest amount.
3. WHEN at least one Persona is a Consistent_Persona, THE Autopsy_Engine SHALL list as Differing_Personas every Consistent_Persona whose Consensus_Price is not equal to the Baseline within Price_Tolerance.
4. THE Autopsy_Engine SHALL order the Differing_Personas as fresh, phone, mac, returning, elsewhere.
5. WHILE no Persona is a Consistent_Persona, THE Autopsy_Engine SHALL report no Baseline and an empty Differing_Personas list.
6. THE Autopsy_Engine SHALL exclude Inconsistent_Personas and Unconfirmed_Personas from the Differing_Personas list.

### Requirement 6: Report the Likely Factors

**User Story:** As a consumer advocate, I want a hint about which factors the price seems to depend on, so that I know where to look next.

#### Acceptance Criteria

1. WHILE the Verdict is "Prices differ" and the fresh Persona is a Consistent_Persona, THE Autopsy_Engine SHALL set the Likely_Factors to the distinct Factor_Categories of the Differing_Personas, each listed once, in the order `device`, `history`, `location`.
2. WHILE the Verdict is "Prices differ" and the fresh Persona is a Consistent_Persona, WHEN the Differing_Personas list is exactly [phone, mac], THE Autopsy_Engine SHALL set the Likely_Factors to [`device`].
3. WHILE the Verdict is "Prices differ" and the fresh Persona is a Consistent_Persona, WHEN the Differing_Personas list is exactly [returning], THE Autopsy_Engine SHALL set the Likely_Factors to [`history`].
4. WHILE the Verdict is "Prices differ" and the fresh Persona is a Consistent_Persona, WHEN the Differing_Personas list is exactly [phone, elsewhere], THE Autopsy_Engine SHALL set the Likely_Factors to [`device`, `location`].
5. WHILE the Verdict is "Prices differ" and the fresh Persona is not a Consistent_Persona, THE Autopsy_Engine SHALL set the Likely_Factors to [`unknown`].
6. WHILE the Verdict is not "Prices differ", THE Autopsy_Engine SHALL set the Likely_Factors to an empty list.

### Requirement 7: Compare the User's Price With the Fresh Ghost

**User Story:** As a shopper, I want to know whether the price I saw matches what a fresh visitor sees, so that I can tell whether my own price looks personalized.

#### Acceptance Criteria

1. WHEN no User_Price is provided, THE Autopsy_Engine SHALL set the User_Price_Match to `not_provided`.
2. WHEN a User_Price is provided and the fresh Persona is a Consistent_Persona whose Consensus_Price is equal to the User_Price within Price_Tolerance, THE Autopsy_Engine SHALL set the User_Price_Match to `matches`.
3. WHEN a User_Price is provided and the fresh Persona is a Consistent_Persona whose Consensus_Price is not equal to the User_Price within Price_Tolerance, THE Autopsy_Engine SHALL set the User_Price_Match to `differs`.
4. WHEN a User_Price is provided and the fresh Persona is not a Consistent_Persona, THE Autopsy_Engine SHALL set the User_Price_Match to `unavailable`.
5. THE Autopsy_Engine SHALL compute the Verdict independently of the User_Price.

### Requirement 8: Keep Report Content Observational

**User Story:** As a journalist, I want the report to state what was observed without accusing the retailer, so that I can publish the findings fairly.

#### Acceptance Criteria

1. THE Autopsy_Engine SHALL include the Legitimate_Reasons list in every Autopsy_Report.
2. THE Autopsy_Engine SHALL include in the Legitimate_Reasons list the entries "location-based tax or shipping", "stock levels", "A/B tests" and "time of day".
3. THE Autopsy_Engine SHALL express the Verdict, Verdict_Reason, each Likely_Factors entry and User_Price_Match using only the values defined in the Glossary.

### Requirement 9: Serialize the Autopsy Report

**User Story:** As a developer building streaming and shareable result pages later, I want the report to convert to and from JSON without losing precision, so that saved and streamed results match the computed ones.

#### Acceptance Criteria

1. THE Report_Serializer SHALL convert an Autopsy_Report to a JSON-compatible dictionary in which every Money amount is a string produced from the `Decimal` amount.
2. WHEN a dictionary produced by the Report_Serializer is provided, THE Report_Serializer SHALL convert the dictionary back into an Autopsy_Report.
3. FOR ALL valid Autopsy_Reports, converting to a dictionary, then to a JSON string, then back to a dictionary, then back to an Autopsy_Report SHALL produce an Autopsy_Report equal to the original (round-trip property).
4. IF a dictionary is missing a required field or holds a value outside the values defined in the Glossary, THEN THE Report_Serializer SHALL raise a validation error that names the field.
5. WHEN the Report_Serializer converts the summary of a Persona that is not a Consistent_Persona, THE Report_Serializer SHALL omit the Consensus_Price key from that Persona's entry in the dictionary.
6. THE Report_Serializer SHALL write the Differing_Personas, Blocked_Personas and Likely_Factors as JSON arrays that keep the order of the Autopsy_Report.
7. WHEN the Report_Serializer converts a run that carries an Extraction_Method, THE Report_Serializer SHALL write the Extraction_Method in that run's entry of the dictionary.
8. WHEN the Report_Serializer converts a run that carries no Extraction_Method, THE Report_Serializer SHALL omit the Extraction_Method key from that run's entry in the dictionary.

### Requirement 10: Normalize Price Strings

**User Story:** As a developer, I want price strings in common international formats parsed into exact Money, so that prices from different pages and locales can be compared.

#### Acceptance Criteria

1. WHEN the Normalizer receives "$1,299.00", THE Normalizer SHALL return Money with amount 1299.00 and currency USD.
2. WHEN the Normalizer receives "1.299,00 €", THE Normalizer SHALL return Money with amount 1299.00 and currency EUR.
3. WHEN the Normalizer receives "USD 12", THE Normalizer SHALL return Money with amount 12 and currency USD.
4. THE Normalizer SHALL recognize the currency symbols "$" (USD), "€" (EUR), "£" (GBP), "¥" (JPY) and "₹" (INR), and any three-letter ISO 4217 code placed before or after the amount, with or without a space.
5. WHEN a price string contains both "." and ",", THE Normalizer SHALL treat the separator whose last occurrence is later in the string as the decimal separator and the other separator as the grouping separator.
6. WHEN a price string contains one kind of separator that appears exactly once and is followed by exactly three digits, THE Normalizer SHALL treat the separator as a grouping separator.
7. WHEN a price string contains one kind of separator that appears exactly once and is followed by one, two, or more than three digits, THE Normalizer SHALL treat the separator as the decimal separator.
8. WHEN a price string contains one kind of separator that appears more than once, THE Normalizer SHALL treat the separator as a grouping separator.
9. WHERE a currency hint is supplied to the Normalizer, THE Normalizer SHALL use the currency hint when the price string contains no ISO code and no currency symbol, or when the price string contains only the "$" symbol.
10. IF a price string contains no amount, contains an unrecognized currency marker, or contains a negative amount, THEN THE Normalizer SHALL return a parse error that includes the original string.
11. IF a price string contains no ISO code and no currency symbol and no currency hint is supplied, THEN THE Normalizer SHALL return a parse error that includes the original string.
12. THE Normalizer SHALL ignore leading and trailing whitespace, non-breaking spaces and thin spaces in the price string.
13. THE Normalizer SHALL produce the amount as a `Decimal` built from the parsed digits without passing through a float.
14. FOR ALL price strings that the Normalizer parses successfully, normalizing the Canonical_Price_String of the result SHALL produce Money equal to the first result (idempotence property).
15. IF a price string contains both "." and "," and neither separator's last occurrence is later in the string than the other's, THEN THE Normalizer SHALL return a parse error that includes the original string. (This is a defensive guard; it cannot occur for well-formed input because the two characters occupy different positions.)

### Requirement 11: Format Money Canonically

**User Story:** As a developer, I want one canonical text form for Money, so that prices print the same way everywhere and survive a parse round trip.

#### Acceptance Criteria

1. THE Formatter SHALL format Money as a Canonical_Price_String.
2. WHEN the Formatter formats Money whose amount has fewer decimal places than the currency's Minor_Unit_Digits, THE Formatter SHALL pad the amount with trailing zeros to the Minor_Unit_Digits.
3. WHEN the Formatter formats Money whose amount has more decimal places than the currency's Minor_Unit_Digits, THE Formatter SHALL print every decimal place of the amount.
4. FOR ALL valid Money values, formatting then parsing with the Normalizer SHALL produce Money with the same currency code and a numerically equal `Decimal` amount (round-trip property).
5. FOR ALL valid Money values, formatting, parsing, then formatting again SHALL produce the same Canonical_Price_String as the first formatting.

### Requirement 12: Extract the Price From HTML in a Fixed Order

**User Story:** As a developer, I want the price taken from the most reliable structured data first, and the method recorded, so that each ghost's price is traceable to its source.

#### Acceptance Criteria

1. WHEN the HTML contains a JSON-LD script with a schema.org Product whose offers include an Offer with a price and a priceCurrency, THE Extractor SHALL return that price as Money with Extraction_Method `json_ld`.
2. WHEN JSON-LD data nests the Product inside an `@graph` array or provides offers as a list, THE Extractor SHALL use the first Offer that has a price.
3. WHEN JSON-LD yields no price and the HTML contains an element with `itemprop="price"`, THE Extractor SHALL return the price from the element's `content` attribute, or from the element's text when no `content` attribute is present, with the currency from `itemprop="priceCurrency"`, and with Extraction_Method `microdata`.
4. WHEN JSON-LD and microdata yield no price and the HTML contains a `meta` tag with property `product:price:amount` or `og:price:amount`, THE Extractor SHALL return that amount with the currency from `product:price:currency` or `og:price:currency`, and with Extraction_Method `opengraph`.
5. WHEN JSON-LD, microdata and OpenGraph yield no price and an LLM_Fallback is configured, THE Extractor SHALL pass the first 20,000 characters of the Visible_Text to the LLM_Fallback.
6. WHEN the LLM_Fallback returns a candidate price string and the Normalizer parses the candidate successfully using the LLM_Fallback's currency code as the currency hint, THE Extractor SHALL return the parsed Money with Extraction_Method `llm`.
7. WHEN JSON-LD, microdata and OpenGraph yield no price and no LLM_Fallback is configured, THE Extractor SHALL return a not-found Extraction_Result.
8. IF a JSON-LD script contains invalid JSON, THEN THE Extractor SHALL skip that script and continue with the next script or the next method.
9. IF a structured-data price fails to parse with the Normalizer, THEN THE Extractor SHALL continue with the next method.
10. IF the LLM_Fallback raises an error, returns no candidate, or returns a candidate that the Normalizer cannot parse, THEN THE Extractor SHALL return a not-found Extraction_Result that includes the reason.
11. WHEN an earlier method in the order JSON-LD, microdata, OpenGraph, LLM_Fallback yields a price, THE Extractor SHALL return that price without calling any later method.
12. THE Extractor SHALL accept the LLM_Fallback as a constructor or function argument so that tests can supply a mock implementation.
13. THE Extractor SHALL extract prices from the HTML string alone, without network access.

### Requirement 13: Represent Money Exactly

**User Story:** As a developer, I want Money to reject anything other than an exact, finite decimal amount, so that a float or an undefined number can never reach a price comparison.

#### Acceptance Criteria

1. WHEN a Money value is constructed with a finite `Decimal` amount, THE Money_Type SHALL accept the amount unchanged, keeping every digit and decimal place given.
2. IF a Money value is constructed with an amount that is not a `Decimal`, such as a `float` or an `int`, THEN THE Money_Type SHALL raise a validation error that names the received type.
3. IF a Money value is constructed with a `Decimal` amount that is NaN or infinite, THEN THE Money_Type SHALL raise a validation error that includes the amount.
