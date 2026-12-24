# QA Review – AI-Generated Restful Booker Test Cases

## Scope
Reviewed the AI-generated CSV containing TC_001–TC_032 for `POST /booking`.

## Coverage summary

| Category | Test cases | Count |
|---|---|---:|
| Positive | TC_001–TC_004 | 4 |
| Negative | TC_005–TC_017 | 13 |
| Boundary | TC_018–TC_025 | 8 |
| Edge | TC_026–TC_032 | 7 |
| **Total** | **TC_001–TC_032** | **32** |

## What the AI did well
- Covered the four requested scenario categories.
- Included missing fields, empty body, malformed JSON, data-type variations, date variations, null values, Unicode, and extra fields.
- Flagged several undocumented behaviors instead of presenting every assumption as confirmed.
- Left Actual Result and Status blank.

## Findings requiring review

| Test case(s) | Finding | QA action |
|---|---|---|
| TC_003 | `additionalneeds` is treated as optional without evidence in the supplied requirement. | Confirm optionality in the API contract. |
| TC_005–TC_011 | Missing fields are described as requiring 4xx responses, while mandatory-field rules are not established by the supplied prompt alone. | Confirm required fields and documented error behavior. |
| TC_013–TC_014 | Specific 400 response expectations are asserted. | Verify against the API contract; otherwise mark response details as unspecified. |
| TC_024 | HTTP 200 is suggested conditionally for single-character names. | Do not finalize without a documented rule and response contract. |
| TC_029 | Unicode acceptance and HTTP 200 are assumed. | Treat as behavior to verify unless the contract defines it. |
| TC_004, TC_017 | Header/content-negotiation checks are useful API checks but are not core booking-field scenarios. | Keep them in a separate header/content-type coverage group if helpful. |

## Additional scenarios to consider
These are candidate tests, not confirmed business rules:
1. Missing `Content-Type` header.
2. `totalprice` set to `null`.
3. `depositpaid` set to `null`.
4. Empty `bookingdates` object.
5. Invalid `checkout` date format.
6. Very large request payload.
7. Empty `firstname` and `lastname` tested separately.

## Important QA principle
A scenario can be worth testing even when its expected behavior is unknown. Keep the scenario, but mark the expected result or business rule as **Needs clarification**. Do not invent a status code, error message, or validation rule.

## Review conclusion
The generated set provides a useful first draft with broad scenario coverage. It is not an approved test specification. Validate mandatory fields, optional fields, data types, date rules, and response codes against the authoritative API documentation before execution.

**Execution status:** Not executed. Actual Result and Status remain blank.
