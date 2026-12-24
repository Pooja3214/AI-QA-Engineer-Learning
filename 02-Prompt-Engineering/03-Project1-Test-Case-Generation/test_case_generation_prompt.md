# RICE-POT Prompt – Restful Booker Test Case Generation

**Role:** Act as a Senior QA Engineer with expertise in REST API testing.

**Instructions:** Generate test cases for the Restful Booker `POST /booking` API covering:
- Positive test cases
- Negative test cases
- Boundary test cases
- Edge cases

**Context:** Use this request structure:

```json
{
  "firstname": "John",
  "lastname": "Smith",
  "totalprice": 150,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2026-12-25",
    "checkout": "2026-12-28"
  },
  "additionalneeds": "Breakfast"
}
```

**Examples:** Use sample scenarios such as valid booking creation, a missing `firstname`, and a zero `totalprice`. Treat these as examples to explore, not as proof of undocumented validation rules.

**Parameters:**
- Use the supplied JSON request structure.
- Do not invent validation rules or undocumented business behavior.
- Identify missing or unclear requirements separately.
- Do not execute API requests.
- Do not claim an expected status code or validation response unless it is supported by the API contract.
- Keep `Actual Result` and `Status` blank because the tests have not been executed.

**Output:** Return CSV with these columns:

`Test Case ID, Test Scenario, Test Steps, Test Data, Expected Result, Actual Result, Status`

**Tone:** Professional and concise.
