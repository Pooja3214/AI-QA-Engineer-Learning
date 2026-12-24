# Prompt Engineering — Practical Examples

## 1. Zero-Shot Prompting

**Meaning:** Give the AI a task without providing examples.

**QA Prompt:**

Generate 10 test cases for a login page with username and password fields. Include positive and negative scenarios.

## 2. Few-Shot Prompting

**Meaning:** Provide a few examples so the AI understands the expected format.

**QA Prompt:**

Generate test cases using this format:

Example:
- Test Scenario: Verify valid login
- Test Data: Valid username and password
- Expected Result: User successfully logs in

Now generate 5 additional test cases for a login page.

## 3. Role-Based Prompting

**Meaning:** Assign a role to the AI to guide its response.

**QA Prompt:**

Act as a Senior Automation QA Engineer with 5 years of experience. Review the following login requirement and identify positive, negative, and boundary test scenarios.

## 4. Structured Output Prompting

**Meaning:** Ask the AI to return information in a specific format.

**QA Prompt:**

Generate login test cases in a table with these columns:
- Test Case ID
- Scenario
- Test Data
- Steps
- Expected Result
- Priority

## 5. Context-Based Prompting

**Meaning:** Provide relevant background information before asking a question.

**QA Prompt:**

Context: I am testing a banking application. Users can transfer money between accounts. The transfer amount must be greater than zero and cannot exceed the available balance.

Generate positive, negative, and boundary test scenarios.

## Key Learning

A good prompt should clearly define:
- Role
- Context
- Task
- Constraints
- Expected output format

