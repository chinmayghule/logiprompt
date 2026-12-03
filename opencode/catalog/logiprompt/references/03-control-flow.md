# 03 — Control Flow Reference

**LogiPrompt 0.2.0 · Draft**

Control-flow statements describe order, branching, repetition, temporary values and task termination. They are optional; use them only when the sequence or condition matters.

## Syntax overview

| Keyword | Purpose |
| --- | --- |
| SET | Create or update a task-local variable |
| IF | Begin a conditional block |
| ELSE IF | Check another condition if previous conditions were false |
| ELSE | Define the alternative branch |
| END IF | Close a conditional block |
| AND | Require both conditions |
| OR | Require at least one condition |
| NOT | Negate a condition |
| FOR EACH | Repeat instructions for each item in a collection |
| IN | Identify the collection used by FOR EACH |
| LIMIT | Set a maximum number of loop iterations |
| END FOR | Close a FOR EACH block |
| WHILE | Repeat while a condition remains true |
| END WHILE | Close a WHILE block |
| BREAK | Exit the nearest loop |
| CONTINUE | Skip the rest of the current loop iteration |
| STOP | Abort the current task |
| RETURN | Finish the task and return a result |

All reserved words are uppercase. Write one statement per line.

## Indentation and block structure

- Use four spaces for each indentation level.
- A block begins with its opening statement.
- A block ends with its matching END statement.
- Nest blocks by increasing indentation.
- Do not use braces or semicolons.
- Natural-language instructions can appear inside a block.

```text
IF the product does not exist
    Report that the product cannot be updated.
ELSE
    Update the product.
END IF
```

Use the exact closing statement: END IF, END FOR or END WHILE. Do not substitute END or EXIT.

## Assignment: SET

Syntax:

```text
SET variable_name = value
```

Rules:
- Variable names use lowercase snake_case.
- SET creates a variable or updates its existing value.
- Values may be numbers, short text, lists or natural-language descriptions.
- Variables are local to the current task; they do not persist between separate prompts.
- Assignment is an instruction to the agent, not a change to application data or source code.

A variable may contain a conceptual collection that the agent must discover. It does not have to be a pre-existing programming variable.

## Conditions: IF, ELSE IF and ELSE

```text
IF condition
    instructions
ELSE IF another_condition
    instructions
ELSE
    instructions
END IF
```

The condition may be expressed in ordinary language. Use AND, OR and NOT for logical conditions. Precedence is NOT, then AND, then OR. When a condition is difficult to read, use nested IF blocks instead of a complicated expression.

```text
IF the user is authenticated AND the cart belongs to that user
    Allow the cart operation.
END IF
```

ELSE IF and ELSE are optional. END IF is required.

## Repetition: FOR EACH

```text
FOR EACH item IN collection
    instructions
END FOR
```

Use FOR EACH when the same operation must be performed for every item in a known or discoverable collection. Item and collection identifiers use lowercase snake_case.

An optional LIMIT may cap the number of items. If the collection may be unbounded or very large, specify LIMIT. Do not use FOR EACH to justify indiscriminate repository-wide changes.

BREAK exits the nearest enclosing loop. CONTINUE skips the remainder of the current iteration and proceeds to the next item.

## Repetition: WHILE

```text
WHILE condition LIMIT positive_integer
    instructions
END WHILE
```

LIMIT is mandatory for WHILE. This prevents an open-ended instruction loop. When the limit is reached and the condition remains true, stop looping and report the remaining condition. Do not silently claim success.

## Loop control: BREAK and CONTINUE

BREAK exits the nearest FOR EACH or WHILE loop. It does not automatically terminate the whole task.

CONTINUE skips the remaining instructions in the current iteration and starts the next iteration.

```text
FOR EACH product IN products LIMIT 100
    IF product is invalid
        CONTINUE
    END IF

    IF product is discontinued
        BREAK
    END IF

    Process the product.
END FOR
```

Neither BREAK nor CONTINUE can cross a function boundary or target an outer loop directly.

## Task termination: STOP and RETURN

### STOP — abort

STOP means the agent must not continue the requested task because a blocker or forbidden condition has been encountered. STOP does not undo work already performed. The agent must report completed changes, remaining work and the reason for stopping.

### RETURN — finish with a result

RETURN ends the current function and provides a result to its caller. At the top level, RETURN ends the task and provides the final result. RETURN does not imply that code was changed or verification succeeded.

## Avoid unnecessary pseudocode

Do not introduce control flow merely to make a prompt look technical. Prefer:

```text
TASK: FIX
GOAL: Correct the cart total calculation.
```

over an artificial conditional wrapper around the same instruction.
