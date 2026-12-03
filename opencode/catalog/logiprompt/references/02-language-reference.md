# 02 — Language Reference

**LogiPrompt 0.2.0 · Draft**

This page defines reserved instruction fields and allowed values. Reserved names are case-sensitive and must be written exactly as shown.

## Field registry

| Field | Required? | Value type | Meaning |
| --- | --- | --- | --- |
| TASK | Optional | Closed list | Type of operation |
| GOAL | Recommended | Natural language | Desired outcome |
| START | Optional | Natural language or reference | Starting point for investigation |
| CONTEXT | Optional | Natural language or references | Relevant background |
| SCOPE | Optional | Natural language | Work boundaries |
| RULES | Optional | Natural language | Mandatory requirements and restrictions |
| AUTONOMY | Optional | LOW, NORMAL or HIGH | Permitted discretion |
| CHECK | Optional | Natural language | Verification requirements |
| OUTPUT | Optional | Natural language | Expected result or report |

A field may contain multiple lines. Its content continues until the next reserved field, a control-flow statement at the same indentation level, or the end of the prompt.

Do not repeat a field within one prompt. Combine multiple requirements under that field as a list.

## TASK: valid values

TASK is a closed list. Use only these values:

| Value | Exact meaning | Code modification |
| --- | --- | --- |
| ASK | Answer a question using available context; inspect sources when needed | Not permitted |
| EXPLAIN | Inspect and explain existing code or behaviour | Not permitted |
| FIND | Locate files, symbols, definitions or execution paths | Not permitted |
| INVESTIGATE | Gather evidence to establish behaviour, cause or facts | Not permitted |
| REVIEW | Evaluate existing code or changes against requirements and engineering quality | Not permitted |
| DESIGN | Develop or evaluate a solution without implementing it | Not permitted |
| PLAN | Produce an implementation plan without carrying it out | Not permitted |
| FIX | Diagnose and correct an existing defect | Permitted within scope |
| IMPLEMENT | Add or modify requested functionality | Permitted within scope |
| VERIFY | Run checks and establish whether specified behaviour works | Not permitted by default |

Use FIND when you know what you want located. Use INVESTIGATE when you need to understand a situation or find a cause. Use REVIEW when you already have work that needs evaluation. Use DESIGN when you need a solution or architecture proposal. Use PLAN when you need an ordered implementation approach. Use FIX when existing behaviour is defective. Use IMPLEMENT when adding or changing intended functionality. Use VERIFY when checking existing work without changing it.

ASK, EXPLAIN, FIND, INVESTIGATE, REVIEW, DESIGN, PLAN and VERIFY are read-only with respect to application source. They may inspect files and run safe read-only checks. They must not silently turn into implementation work.

FIX and IMPLEMENT may modify source files and directly necessary tests or supporting files, subject to SCOPE, RULES and AUTONOMY.

If TASK is omitted, infer the intended operation. If it is unclear whether code changes are authorised, inspect and explain rather than editing.

## Field definitions

### GOAL

The result the user wants, expressed in natural language. Prefer the outcome over a list of implementation steps.

### START

A starting point: a file, folder, symbol, feature area, error, user journey or description of where to begin. It may be an OpenCode @ mention.

START is not an exhaustive allowlist. The agent may follow relevant dependencies and inspect or modify directly affected files within the task boundary. If the starting point is unknown, omit START. The default is to discover relevant entry points. There is no DISCOVER value.

### CONTEXT

Background that helps interpret the task: accepted decisions, relevant prior findings, links, expected behaviour, reproduction steps or domain terminology. Avoid duplicating large project documents unnecessarily; identify the authoritative source and relevant section.

### SCOPE

Defines the boundary of the work: what to inspect, modify, include, or explicitly exclude. A scope may cover multiple files or subsystems; it need not list every file in advance.

### RULES

Mandatory conditions that must be preserved. Examples: do not change an accepted product rule; preserve the public API contract; do not introduce another dependency; do not perform unrelated refactoring.

RULES are stronger than implementation suggestions. If a rule conflicts with the stated goal, report the conflict rather than silently choosing one.

### AUTONOMY

Controls the agent's discretion over how to achieve the goal. Valid values and their exact permissions are defined below.

### CHECK

States how to establish whether the requested result works. It may name test cases, commands, expected behaviour or evidence.

### OUTPUT

Defines what the agent should return: a concise answer, changed-file summary, diagnosis, plan, test report or another deliverable.

## AUTONOMY: valid values

The default is NORMAL.

### LOW — narrow discretion

- Inspect the named starting point and directly necessary references.
- Modify only explicitly authorised files.
- Do not add unlisted files, broaden the implementation or refactor.
- If a necessary change falls outside the authorised files, stop and report it.
- Do not make consequential design decisions independently.

Use LOW when the task must be tightly contained or when you want to approve each expansion.

### NORMAL — bounded discretion (default)

- Discover relevant entry points, dependencies, callers and tests.
- Inspect additional files directly related to the requested behaviour.
- Modify directly affected files, tests and supporting code as needed.
- Make routine, reversible implementation decisions consistent with project conventions.
- Make small supporting changes necessary for correctness.
- Do not perform unrelated refactoring or add unrelated features.
- Escalate material decisions involving security boundaries, data integrity, public contracts, accepted product rules, irreversible operations or major architecture.

NORMAL gives discretion over the means, not permission to change the goal.

### HIGH — expanded discretion within the goal

- Reorganise or refactor affected modules when justified.
- Choose among reasonable implementation approaches.
- Modify multiple interconnected components when required.
- Make ordinary design decisions without asking for routine approval.
- Explain consequential trade-offs in the report.

HIGH does not authorise unrelated features, silent changes to product requirements, violation of RULES, or changes to security boundaries, irreversible data operations and other decisions that require user approval.

## Autonomy comparison

| Behaviour | LOW | NORMAL | HIGH |
| --- | --- | --- | --- |
| Discover directly relevant files | Limited | Yes | Yes |
| Follow dependencies and callers | Only as necessary to specified work | Yes | Yes |
| Modify unlisted but directly affected files | No | Yes | Yes |
| Make routine reversible decisions | Very limited | Yes | Yes |
| Refactor affected modules | Only if explicitly authorised | Small/local only | When justified |
| Expand beyond the feature boundary | No | No | No |
| Change accepted product rules silently | No | No | No |
| Override tool permissions | No | No | No |

## Recommended field combinations

| Situation | Useful fields |
| --- | --- |
| Simple question | TASK, GOAL |
| Explain a file | TASK, GOAL, START |
| Find an implementation | TASK, GOAL |
| Investigate a defect | TASK, GOAL, START, CONTEXT, OUTPUT |
| Implement a feature | TASK, GOAL, SCOPE, RULES |
| Multi-file change | TASK, GOAL, CONTEXT, SCOPE, AUTONOMY, CHECK |
| Strictly limited edit | TASK, GOAL, START, SCOPE, AUTONOMY |
| Verification request | TASK, GOAL, CHECK, OUTPUT |

## Reserved words are not interchangeable

Use canonical spellings. Do not introduce synonyms as protocol fields.

| Canonical | Do not substitute |
| --- | --- |
| GOAL | OBJECTIVE, INTENT |
| START | TARGET, ENTRY |
| RULES | CONSTRAINTS, DONT |
| CHECK | VERIFY (as a field name) |
| OUTPUT | REPORT |

The words in the right column can still appear in ordinary prose; they are simply not reserved field names.
