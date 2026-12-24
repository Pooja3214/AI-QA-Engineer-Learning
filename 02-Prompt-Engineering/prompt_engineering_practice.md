# Chapter 02 -- Prompt Engineering Practice

## Learning objectives

By completing this chapter, you should be able to:

-   Write clear prompts for QA tasks.
-   Use zero-shot, one-shot and few-shot prompting.
-   Apply role-based prompting and prompt chaining.
-   Request structured outputs such as tables and JSON.
-   Add constraints to reduce unsupported assumptions.
-   Review AI-generated test cases for requirement accuracy.

------------------------------------------------------------------------

## 1. Anatomy of a Prompt

A prompt is the instruction or input given to an AI model.

A useful QA prompt can contain these six components:

  -----------------------------------------------------------------------
  Component               Purpose                 Example
  ----------------------- ----------------------- -----------------------
  Role                    Defines the perspective Act as a Senior QA
                          the AI should take.     Engineer.

  Context                 Provides background     We are testing a
                          information.            banking application's
                                                  fund-transfer feature.

  Task                    Explains what the AI    Generate positive and
                          should do.              negative test cases.

  Constraints             Defines rules and       Do not assume
                          limitations.            functionality that is
                                                  not in the
                                                  requirements.

  Output format           Specifies how the       Return a table with
                          response should be      test case ID, steps and
                          presented.              expected result.

  Examples                Shows the AI the        Provide one sample test
                          expected style or       case in the required
                          pattern.                format.
  -----------------------------------------------------------------------

Not every prompt needs all six components. Use the components that help
the AI understand the task and produce the required result.

### QA example

**Role:** Act as a Senior Automation QA Engineer.

**Context:** We are testing a login page with email and password fields.

**Task:** Generate five positive and five negative login test cases.

**Constraints:** - Do not invent functionality. - Avoid duplicate
scenarios. - Use only the supplied requirements.

**Output format:** Return a table containing Test Case ID, Scenario,
Steps and Expected Result.

**Example:** Include one sample row to demonstrate the expected format.

------------------------------------------------------------------------

## 2. Zero-Shot Prompting

**Meaning:** Asking the AI to perform a task without providing an
example.

### QA example

> Generate five negative test cases for a login page with email and
> password fields. Include the scenario, steps and expected result.

**When useful:** When the task is clear and does not require a sample
response format beyond the instructions provided.

------------------------------------------------------------------------

## 3. One-Shot Prompting

**Meaning:** Providing exactly one example before asking the AI to
perform a similar task.

### QA example

> Generate test cases for a login page.
>
> Example: - Scenario: Valid login - Expected Result: User successfully
> logs in.
>
> Now generate test cases for password-reset functionality using the
> same format.

**When useful:** When one example is enough to show the expected
structure or style.

------------------------------------------------------------------------

## 4. Few-Shot Prompting

**Meaning:** Providing multiple examples to guide the AI's response.

### QA example

Provide these examples:

-   Valid login → Login successful.
-   Invalid password → Error message displayed.

Then ask:

> Generate test cases for account lockout functionality using the same
> format.

**When useful:** When the AI needs several examples to follow a
particular pattern consistently.

### Difference between the three techniques

  Technique     Number of examples
  ----------- --------------------
  Zero-Shot                      0
  One-Shot                       1
  Few-Shot               2 or more

------------------------------------------------------------------------

## 5. Chain-of-Thought (CoT) Prompting

**Meaning:** Asking the AI to approach a problem in logical steps and
provide a concise explanation of its approach.

### QA example

> Analyze this login requirement in steps. Identify the validation
> rules, possible failure scenarios and missing requirements. Then
> suggest test scenarios.

**When useful:** For tasks that benefit from structured analysis, such
as requirement review and test-scenario identification.

**Note:** Ask for a concise explanation, key steps or conclusions. You
do not need the model's hidden internal reasoning.

------------------------------------------------------------------------

## 6. Role-Based Prompting

**Meaning:** Assigning a role or professional perspective to the AI.

### QA example

**Without a role:**

> Review this login functionality.

**With a role:**

> Act as a Senior Automation QA Engineer. Review this login
> functionality and identify positive, negative and boundary test
> scenarios.

**When useful:** When the response should reflect a particular
professional perspective, level of expertise or domain.

------------------------------------------------------------------------

## 7. Prompt Chaining

**Meaning:** Breaking a larger task into smaller prompts, where the
output from one step is used as input to the next step.

### QA example: Banking fund transfer

1.  **Requirement analysis:** Analyze the fund-transfer requirement and
    identify rules and ambiguities.
2.  **Test case generation:** Generate test cases using the analyzed
    requirements.
3.  **Automation script generation:** Generate Selenium Java scripts for
    the approved test cases.

The output of each step becomes input for the next step.

**When useful:** For workflows with multiple stages, rather than asking
one prompt to complete everything at once.

------------------------------------------------------------------------

## 8. Structured Output Prompting

**Meaning:** Asking the AI to return information in a specific format,
such as a table, JSON, XML or CSV.

### QA example

> Generate two login test cases and return the result in JSON format
> with these fields: `testCaseId`, `scenario`, `steps` and
> `expectedResult`.

Example structure:

``` json
[
  {
    "testCaseId": "TC_01",
    "scenario": "Valid login",
    "steps": "Enter valid credentials",
    "expectedResult": "User logs in successfully"
  }
]
```

**When useful:** When results need to be consistent, reviewed, reused or
processed by scripts and other tools.

------------------------------------------------------------------------

## 9. Constraints / Negative Prompting

**Meaning:** Explicitly telling the AI what rules it must follow or what
it must avoid.

### QA example

> Generate login test cases.
>
> Constraints: - Do not generate duplicate scenarios. - Do not assume
> requirements that are not provided. - Do not include unrelated
> functionality. - Do not generate automation code.

**When useful:** To limit the response, reduce irrelevant content and
discourage unsupported assumptions.

------------------------------------------------------------------------

## 10. Hands-on Exercise: Banking Fund-Transfer Test Cases

### Requirement

A banking application allows users to transfer money between accounts.

The stated rules are:

1.  Transfer amount must be greater than zero.
2.  Sender must have sufficient balance.
3.  Invalid account numbers must be rejected.

### My prompt

**Role:**

Act as a Senior QA Engineer. Analyze the requirements of a banking
application's money-transfer functionality.

**Context:**

The functionality must follow these rules:

-   Transfer amount must be greater than zero.
-   Sender must have sufficient balance.
-   Invalid account numbers must be rejected.

**Task:**

Create test cases covering:

-   Positive scenarios
-   Negative scenarios
-   Boundary-value scenarios
-   Edge cases

**Constraints:**

1.  Do not assume anything beyond the given requirements.
2.  Do not execute the test cases.
3.  Do not invent missing requirements.
4.  If anything is missing or unclear in the requirements, list it
    separately as a suggestion.

**Output format:**

Return the test cases in a table with these columns:

-   Test Case ID
-   Test Steps
-   Test Data
-   Actual Result
-   Expected Result
-   Status

### Improved prompt

**Role:**

Act as a Senior QA Engineer with experience in banking application
testing.

**Context:**

Analyze the money-transfer functionality of a banking application.

The functionality follows these requirements:

1.  Transfer amount must be greater than zero.
2.  Sender must have sufficient balance.
3.  Invalid account numbers must be rejected.

**Task:**

Generate test cases covering:

-   Positive scenarios
-   Negative scenarios
-   Boundary-value scenarios
-   Edge cases

**Constraints:**

1.  Do not assume any functionality beyond the given requirements.
2.  Do not execute test cases.
3.  Do not invent missing requirements.
4.  If any requirement is unclear or missing, list it separately as a
    suggestion.
5.  Keep Actual Result and Status blank because the test cases have not
    been executed.

**Expected output format:**

Return the test cases in a table with these columns:

-   Test Case ID
-   Test Steps
-   Test Data
-   Actual Result
-   Expected Result
-   Status

### Why the improved prompt is better

-   It clearly separates the role, context, task and constraints.
-   It explicitly says that test cases must not be executed.
-   It prevents the AI from inventing requirements.
-   It keeps Actual Result and Status blank until execution.
-   It asks the AI to report unclear or missing requirements separately.

------------------------------------------------------------------------

## 11. Hallucination Detection and Requirement Traceability

AI may generate details that were not present in the supplied
requirements. QA engineers must review AI output instead of accepting
every generated statement.

### Exercise

Suppose the AI generates this test case:

> Transfer amount must not exceed ₹50,000.

However, the original requirement does not mention a maximum transfer
limit.

**Correct QA action:** Reject this as an unsupported assumption and
report the missing maximum-limit rule as a clarification or suggestion
for the product owner.

Do not treat ₹50,000 as an approved business rule or execute a test
based on it until the requirement is confirmed.

### Key learning

AI-generated test cases must be traceable to approved requirements.
Identify unsupported assumptions, request clarification and keep
unconfirmed rules separate from valid test cases.

------------------------------------------------------------------------

## 12. Chapter 02 -- Quick Revision

  -----------------------------------------------------------------------
  Topic                               Key point
  ----------------------------------- -----------------------------------
  Anatomy of a Prompt                 Role, Context, Task, Constraints,
                                      Format and Examples

  Zero-Shot                           No examples provided

  One-Shot                            One example provided

  Few-Shot                            Multiple examples provided

  Chain-of-Thought                    Encourages structured, step-by-step
                                      problem solving

  Role-Based Prompting                Assigns a role or perspective to
                                      the AI

  Prompt Chaining                     Connects prompts across multiple
                                      steps

  Structured Output                   Requests a specific response format

  Constraints                         Defines what the AI should follow
                                      or avoid

  Hallucination Detection             Identifies unsupported or invented
                                      information
  -----------------------------------------------------------------------

## Chapter completion checklist

-   [ ] Understand the anatomy of a prompt.
-   [ ] Understand Zero-Shot, One-Shot and Few-Shot prompting.
-   [ ] Understand Chain-of-Thought and Role-Based prompting.
-   [ ] Understand Prompt Chaining.
-   [ ] Understand Structured Output and Constraints.
-   [ ] Complete the banking fund-transfer prompt exercise.
-   [ ] Review AI output for unsupported assumptions.
-   [ ] Commit this file to the GitHub repository.

------------------------------------------------------------------------

**Repository location:**

`02-Prompt-Engineering/prompt_engineering_practice.md`
