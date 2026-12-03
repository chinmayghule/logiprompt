# 04 — Examples and Recipes

**LogiPrompt 0.2.0 · Draft**

These examples demonstrate common software-development conversations. They are recipes, not mandatory templates.

## Ask a technical question

```text
TASK: ASK
GOAL: What is the difference between a database index and a unique constraint?
```

Use when you need an answer, not a code change.

## Explain existing code

```text
TASK: EXPLAIN
GOAL: Explain how this component handles loading, empty and error states.
START: @src/components/ProductList.tsx
```

## Find an implementation

```text
TASK: FIND
GOAL: Find where the application decides whether a product can be purchased.
```

No START is necessary when the location is unknown. Discover relevant code and return file and symbol references.

## Investigate a defect without fixing it

```text
TASK: INVESTIGATE
GOAL: Find why the cart sometimes displays an incorrect total.

CONTEXT:
The displayed total differs from the sum of the visible line items.
It happens after a product price has been edited.

OUTPUT:
Return the root cause, evidence, affected files and possible corrections.

RULES:
Do not modify source files.
```

## Review a code change

```text
TASK: REVIEW
GOAL: Review the current changes for functional defects, security problems and regression risks.

START: !git diff

SCOPE:
Focus on correctness, data integrity, error handling and missing tests.
Ignore formatting preferences unless they conceal a real problem.

OUTPUT:
Report actionable findings with severity, file references, consequences and suggested corrections.
```

A review is read-only unless a separate FIX or IMPLEMENT request is made.

## Design a solution

```text
TASK: DESIGN
GOAL: Design a safe inventory reservation approach for checkout.

CONTEXT:
Cart additions must not reserve inventory.
Concurrent checkout attempts must not oversell stock.

SCOPE:
Compare transaction and concurrency approaches.
Consider expiry, cancellation, retries and failure recovery.

OUTPUT:
Recommend the simplest design that satisfies the requirements.
Separate confirmed rules from unresolved product decisions.
```

## Produce an implementation plan

```text
TASK: PLAN
GOAL: Plan the implementation of customer cart persistence.

SCOPE:
Include affected backend, frontend, database and testing work.
Respect existing project architecture.

OUTPUT:
Provide ordered tasks, dependencies, files likely to change and verification criteria.
Do not implement the plan.
```

## Fix a defect

```text
TASK: FIX
GOAL: Fix the incorrect cart total after a product price changes.

START:
Discover the cart calculation and persistence flow.

AUTONOMY: NORMAL

CHECK:
Test unchanged prices, changed prices, unavailable products and repeated cart updates.

OUTPUT:
Summarise the cause, changes, tests and remaining limitations.
```

The starting point is deliberately not a file list. The agent must identify the relevant implementation.

## Implement a multi-file feature

```text
TASK: IMPLEMENT

GOAL:
Add pagination to the product catalogue.

CONTEXT:
Use the existing catalogue API and frontend conventions.

SCOPE:
Include the backend query and response, frontend integration and relevant tests.
Modify directly affected supporting files when necessary.
Do not refactor unrelated catalogue functionality.

RULES:
Preserve existing filtering and sorting behaviour.

AUTONOMY: NORMAL

CHECK:
Test first, middle and final pages, empty results, invalid page values and filtering combined with pagination.

OUTPUT:
Report changed files, implementation decisions and test results.
```

## Work from an incomplete starting point

```text
TASK: FIX
GOAL: Fix the login redirect that sends authenticated users back to the login page.

CONTEXT:
I do not know which component causes the problem.

AUTONOMY: NORMAL

RULES:
Do not change the established authentication architecture.
```

The agent should discover the relevant route, session handling and redirect logic. A missing file reference is not a prohibition against investigating other files.

## Allow necessary supporting changes

```text
TASK: IMPLEMENT
GOAL: Add a product availability indicator to the storefront.

SCOPE:
Include all directly affected frontend and backend code, API types and tests.
Do not list or assume that these are the only files involved.

AUTONOMY: NORMAL
```

The user defines the feature boundary; the agent discovers affected files.

## Strictly restrict modifications

```text
TASK: FIX
GOAL: Correct the typo in the product heading.

START: @src/components/ProductHeading.tsx

SCOPE:
Modify only this file.

AUTONOMY: LOW

CHECK:
Confirm the displayed heading uses the corrected wording.
```

With LOW, the agent must not modify another file without further permission.

## Use conditional behaviour

```text
TASK: INVESTIGATE
GOAL: Determine why the deployment check is failing.

IF the failure is caused by the current changes
    Identify the root cause and propose a correction.
ELSE IF the failure is caused by an unrelated pre-existing issue
    Record the issue and identify its owner.
ELSE
    Report the evidence and remaining uncertainty.
END IF

RULES:
Do not modify files.
```

## Repeat a bounded operation

```text
TASK: VERIFY
GOAL: Check all relevant product-search tests.

SET product_search_test_failures = failures in the product-search test results

FOR EACH failure IN product_search_test_failures LIMIT 10
    Identify the failing assertion.
    Determine whether it is related to the requested change.
    Record the evidence.
END FOR

OUTPUT:
Summarise the test results and unresolved failures.
```

## Stop before a consequential decision

```text
TASK: IMPLEMENT
GOAL: Implement account closure.

RULES:
Do not delete data belonging to stores or outstanding orders without an approved retention policy.

IF account closure requires an unresolved data-retention decision
    STOP and explain the affected data and available options.
END IF
```

STOP is an escalation mechanism, not a substitute for normal investigation.

## A practical daily default

For most ordinary coding requests, start with just:

```text
TASK: FIX
GOAL: [Describe the defect and desired behaviour.]
```

or:

```text
TASK: IMPLEMENT
GOAL: [Describe the feature and desired behaviour.]
```

Add START when you know a useful entry point. Add SCOPE and RULES when boundaries matter. Leave AUTONOMY out unless you need something other than NORMAL.
