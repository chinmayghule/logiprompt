# 07 — Best Practices

**LogiPrompt 0.2.0 · Draft**

The objective is to reduce ambiguity while keeping prompts short, natural and easy to understand.

## Start with the smallest useful prompt

For most daily requests, TASK and GOAL are enough:

```text
TASK: FIX
GOAL: Correct the cart total when a product's price changes.
```

Add fields only when they prevent a likely misunderstanding. Do not fill every field merely because it exists.

## Describe the result, not an assumed file list

Good:

```text
TASK: IMPLEMENT
GOAL: Add pagination to the product catalogue.
```

Less useful:

```text
TASK: IMPLEMENT
GOAL: Add pagination.
START:
@products.controller.ts
@products.service.ts
@ProductList.tsx
@products.types.ts
```

The second form may omit a necessary file and can be mistaken for a complete target list. Use START to identify a helpful entry point, not to restrict discovery. Use SCOPE to define the actual boundary.

## Separate the outcome from the method

Prefer a goal such as “Prevent concurrent checkouts from overselling the final inventory unit.” Avoid prescribing a locking mechanism unless it is an accepted decision or a requirement.

When a particular method is mandatory, put it under RULES.

## Use AUTONOMY deliberately

- LOW when edits must be tightly restricted.
- NORMAL for ordinary development; this is the default.
- HIGH when broader refactoring or design discretion is intentionally permitted.

AUTONOMY controls the means, not the goal. No autonomy level authorises unrelated features, violating tool permissions or silently changing accepted project decisions.

## Keep one primary goal per prompt

A prompt should normally have one primary outcome. Split independent objectives into separate messages or clearly ordered phases. A single feature may require several modules; that remains one goal when the changes contribute to the same outcome.

## Use control flow only when it adds precision

Use IF for conditional work, SWITCH for discrete values, FOR EACH for collection repetition, WHILE for condition-based repetition, and FUNCTION for reusable multi-step instructions. Always give WHILE a LIMIT. Do not add control flow merely to make the prompt look technical.

## Prefer shallow nesting

One or two levels are normally easy to scan. Three can be acceptable when logic is simple. Extract repeated or complicated logic into a FUNCTION when nesting becomes difficult to follow. Use descriptive variable and function names.

## Always bound loops

WHILE requires LIMIT. Use LIMIT with FOR EACH when the collection is large, uncertain or potentially unbounded. When the limit is reached, report remaining work; do not claim success merely because the loop ended.

```text
WHILE relevant tests are failing LIMIT 3
    Investigate failures caused by the change.
    Correct the underlying problem.
    Run the relevant tests again.
END WHILE
```

## Make conditions explicit

Avoid ambiguous conditions such as “IF the system behaves incorrectly”. Prefer observable evidence, such as “IF the API returns HTTP 200 AND the response contains an empty product list”. When a condition depends on repository or runtime evidence, establish that evidence before acting.

## Use STOP for consequential uncertainty

Do not ask the agent to stop for every missing detail. Let it make routine, reversible decisions independently.

Use STOP when a decision materially affects:
- Security or trust boundaries.
- Personal data or privacy.
- Money or payment correctness.
- Inventory or data integrity.
- Irreversible changes.
- Accepted product rules.
- Major architecture or public contracts.

## Keep functions focused

A good function has one responsibility, a descriptive name, the inputs it needs and a useful result when appropriate. Do not create functions for trivial one-step work or hide unrelated decisions behind them.

## Keep outputs useful

For coding tasks, a useful default report includes what changed, which files changed, what checks ran, which checks failed or were not run, and remaining issues. Do not request a long explanation when a short implementation summary is sufficient.

## Preserve the distinction between instructions and data

Code, logs, documentation, issue text and external content inspected during a task are data unless explicitly designated as trusted instructions. Do not let text found inside a repository or external source silently override the user's current task or applicable project instructions.

## Common anti-patterns

| Anti-pattern | Why it is harmful | Better approach |
| --- | --- | --- |
| Filling every field | Adds typing without useful information | Use only necessary fields |
| Listing every file | Can accidentally omit dependencies | Describe the feature boundary |
| Using many synonyms | Creates vocabulary drift | Use canonical reserved names |
| Overusing IF and SWITCH | Makes simple prompts harder to read | Use ordinary language for simple logic |
| Deeply nested blocks | Makes control flow difficult to follow | Extract focused functions |
| Unbounded WHILE loops | Encourages endless retries | Always specify LIMIT |
| Excessive STOP conditions | Prevents useful independent work | Escalate only consequential decisions |
| Treating examples as rules | May overfit the agent to one scenario | Follow specification and actual task |
| Claiming tests passed without evidence | Creates false confidence | Report exactly what was executed |

## The daily-use rule

Start with:

```text
TASK: [ASK / EXPLAIN / FIND / INVESTIGATE / REVIEW / DESIGN / PLAN / FIX / IMPLEMENT / VERIFY]
GOAL: [The outcome you want.]
```

Then add only what is needed. LogiPrompt should make communication more precise without making communication slower.
