# 01 — Getting Started

**LogiPrompt 0.2.0 · Draft**

## The idea

Write the request normally, but use a few fixed labels when they make the instruction clearer. You do not need to fill in every field.

A field starts with its reserved uppercase name followed by a colon. Its value is ordinary language unless the field requires one of the defined values.

## Your first LogiPrompt

```text
TASK: EXPLAIN
GOAL: Explain how this component handles loading and error states.
START: @src/components/ProductList.tsx
```

This means:
- Explain existing behaviour.
- Aim the explanation at loading and error handling.
- Start with the mentioned file.
- Do not modify code. EXPLAIN is read-only.

## The shortest useful forms

A simple question:

```text
TASK: ASK
GOAL: What is the difference between useMemo and useCallback?
```

An explanation request:

```text
TASK: EXPLAIN
GOAL: Explain how this function validates a product before saving it.
START: @src/modules/products/product.service.ts
```

A defect correction:

```text
TASK: FIX
GOAL: Correct the cart total when a product's price changes.
```

A feature request:

```text
TASK: IMPLEMENT
GOAL: Add pagination to the product catalogue.
```

You can omit TASK when the requested operation is obvious. Omit START when you do not know where the implementation lives.

## The fields

- **TASK** — what kind of operation to perform.
- **GOAL** — the outcome you want.
- **START** — where the agent should begin looking.
- **CONTEXT** — useful background, references or known facts.
- **SCOPE** — what work is included or excluded.
- **RULES** — requirements that must not be violated.
- **AUTONOMY** — how much independent discretion the agent has.
- **CHECK** — how to verify the result.
- **OUTPUT** — what the agent should report or produce.

Use exact field names. Do not substitute synonyms such as OBJECTIVE for GOAL or TARGET for START.

## START is not a file whitelist

START means “begin here”, not “only inspect or edit this”.

```text
TASK: FIX
GOAL: Fix the incorrect product availability shown on the storefront.
START: @frontend/src/products/ProductCard.tsx
AUTONOMY: NORMAL
```

The agent should trace the relevant behaviour, inspect directly related API and backend code, and make necessary supporting changes within the task's scope.

If the starting point is unknown, omit START:

```text
TASK: INVESTIGATE
GOAL: Find why product filtering sometimes returns stale results.
```

The agent should discover the relevant entry points itself. Do not invent a value such as DISCOVER for START.

## When to add more structure

Use CONTEXT for background the agent cannot infer from the repository. Use SCOPE to define the feature boundary. Use RULES for non-negotiable requirements. Use AUTONOMY when the default discretion is not appropriate. Use CHECK when verification needs to cover specific cases. Use OUTPUT when you need a particular report or artifact.

Use control-flow statements such as IF and FOR EACH only when a sequence, branch or repetition needs to be explicit. They are optional.

## Defaults

When a field is omitted:

- TASK: infer the operation. If modification intent is ambiguous, do not modify code.
- START: discover relevant entry points.
- CONTEXT: use applicable project instructions and authoritative project documentation.
- SCOPE: stay within the requested outcome and directly necessary supporting work; avoid unrelated changes.
- RULES: follow applicable project requirements, tool permissions and safety restrictions.
- AUTONOMY: NORMAL.
- CHECK: for code changes, run the most relevant safe checks available and report exactly what ran. Do not invent commands or results.
- OUTPUT: provide a concise summary, changed files and verification results when applicable.

LogiPrompt is intended to reduce typing, not create a form-filling exercise.
