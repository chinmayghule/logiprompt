# 06 — Functions, Switch and Nesting

**LogiPrompt 0.2.0 · Draft**

These constructs organise larger prompts: reusable functions, multi-branch selection and nested control-flow blocks. They are optional.

## FUNCTION and CALL

A function is a named, reusable block of prompt instructions. It encapsulates a small piece of work so the main prompt remains readable. It is not executable application code.

### Declaration

```text
FUNCTION function_name(parameter_one, parameter_two)
    instructions
    RETURN result
END FUNCTION
```

### Calling a function

Run a function without capturing a result:

```text
CALL function_name(argument_one, argument_two)
```

Capture its returned result in a task-local variable:

```text
SET result = CALL function_name(argument_one, argument_two)
```

A function must be declared before it is called in the same prompt.

### Example

```text
FUNCTION inspect_module(module_name)
    Find the module's main responsibilities.
    Identify its direct dependencies and relevant tests.
    RETURN a concise inspection summary.
END FUNCTION

SET affected_modules = modules involved in product search

FOR EACH module IN affected_modules LIMIT 10
    SET module_findings = CALL inspect_module(module)
    Review module_findings.
END FOR
```

### Function rules

1. Function names use lowercase snake_case.
2. Declare functions at the top level of the prompt, before the main instructions that call them.
3. Parameters are local to the function. Arguments are passed in the declared order.
4. Variables created inside a function are local to that function unless explicitly returned.
5. A function may return a result using RETURN. Capture it with SET variable = CALL function_name(arguments). If it has no useful result to return, it may finish without a RETURN value.
6. CALL runs the function's instructions in the current task context. It does not create a new agent or a separate model session.
7. A function inherits the parent task's permissions, SCOPE, RULES and AUTONOMY. It cannot expand them.
8. A function cannot change the parent TASK or GOAL.
9. Functions may call other previously declared functions.
10. Nested function declarations and recursive function calls are not supported in version 0.2.0.
11. BREAK and CONTINUE inside a function may only control loops declared inside that same function. They cannot jump into or out of a caller's loop.
12. STOP aborts the whole current task, including the active function call chain.

### RETURN inside and outside functions

- Inside a function, RETURN ends that function and provides its result to the caller.
- At the top level, RETURN ends the task and provides the final result.
- RETURN does not imply that code was changed, tests passed or approval was granted.

Use functions when multi-step instructions repeat, a long prompt benefits from named responsibilities, or a complex operation is clearer as a reusable subtask. Avoid functions for trivial instructions or when a one-use function makes the prompt harder to understand.

## SWITCH, CASE and DEFAULT

SWITCH selects one branch based on the exact value of a selector. It is intended for discrete alternatives such as status values, types or known categories.

```text
SWITCH selector
    CASE value_one
        instructions
    CASE value_two
        instructions
    DEFAULT
        fallback_instructions
END SWITCH
```

DEFAULT is optional and may appear at most once. When present, it must be the final branch.

Example:

```text
SWITCH payment_status
    CASE "success"
        Mark the payment attempt as successful.
    CASE "failure"
        Keep the order unpaid and report the failure.
    CASE "unknown"
        Investigate the payment outcome before retrying.
    DEFAULT
        Report an unsupported payment status.
END SWITCH
```

### SWITCH rules

1. Evaluate the selector once.
2. Compare its value with CASE values using exact equality.
3. Execute only the first matching CASE.
4. If no CASE matches, execute DEFAULT when present.
5. If no CASE matches and DEFAULT is absent, execute no branch.
6. There is no implicit fall-through between CASE branches. BREAK is not required.
7. CASE values must represent discrete alternatives, not ranges or complex predicates.
8. Use IF and ELSE IF for ranges, compound conditions or conditions that require reasoning rather than exact value matching.
9. Do not use BREAK to exit a SWITCH. BREAK is reserved for loop control.

Use IF instead of SWITCH for ranges or compound predicates.

## Nested conditions and loops

Control-flow blocks may be nested. Each block must be indented and closed with its own matching terminator. Use four spaces per nesting level.

### Nested conditional

```text
IF the user is authenticated
    IF the account is active
        Allow the protected operation.
    ELSE
        Explain that the account is inactive.
    END IF
ELSE
    Request authentication.
END IF
```

The inner END IF closes the account-status condition. The outer END IF closes the authentication condition.

### Nested loops

```text
FOR EACH store IN stores LIMIT 20
    FOR EACH product IN store.products LIMIT 100
        IF product is unavailable
            CONTINUE
        END IF

        Inspect the product.
    END FOR
END FOR
```

The first END FOR closes the product loop. The second closes the store loop.

### Mixed nesting

```text
FOR EACH module IN affected_modules LIMIT 10
    IF module is relevant
        FOR EACH test IN module.tests LIMIT 20
            IF test is failing
                Record the failure.
            END IF
        END FOR
    ELSE
        CONTINUE
    END IF
END FOR
```

### Nesting rules

1. Indentation determines visual nesting; matching END statements determine block closure.
2. Every IF, SWITCH, FOR EACH, WHILE and FUNCTION must have its correct closing statement.
3. Do not close an outer block before closing its inner blocks.
4. ELSE and ELSE IF belong to the nearest unmatched IF at the same nesting level.
5. CASE and DEFAULT belong to the nearest open SWITCH.
6. BREAK and CONTINUE affect the nearest enclosing loop, never an outer loop directly.
7. RETURN exits the current function, or the whole task when used at the top level.
8. STOP aborts the whole task, regardless of nesting.
9. Do not nest function declarations.
10. Prefer extracting repeated or complicated logic into a function when nesting becomes difficult to follow.

### Recommended nesting depth

There is no hard maximum:
- One or two nested levels are normally easy to follow.
- Three nested levels are acceptable when conditions are simple.
- More than three nested levels should prompt a review for simplification or function extraction.

This is a readability recommendation, not a parser restriction.

## Complete example

```text
TASK: INVESTIGATE

GOAL:
Find why some products are incorrectly marked unavailable.

FUNCTION inspect_product(product)
    Check its inventory data.
    Check its store status.
    Check its publication status.
    RETURN the findings.
END FUNCTION

SET products_to_check = products shown as unavailable

FOR EACH product IN products_to_check LIMIT 30
    IF product data is missing
        Record the missing data.
        CONTINUE
    END IF

    SWITCH product.availability_status
        CASE "available"
            Compare the frontend display with the backend response.
        CASE "unavailable"
            CALL inspect_product(product)
        CASE "unknown"
            Investigate how the status was produced.
        DEFAULT
            Record an unsupported status.
    END SWITCH
END FOR

OUTPUT:
Summarise the findings and identify the likely root cause.

RULES:
Do not modify application code.
```

## Scope of version 0.2.0

Supported:
- Top-level function declarations.
- Positional function parameters and arguments.
- Function calls and return values.
- Nested function calls, without recursion.
- SWITCH with exact-value CASE branches and optional DEFAULT.
- Nested IF, SWITCH, FOR EACH and WHILE blocks.
- BREAK and CONTINUE within their nearest enclosing loop.

Not supported:
- Recursive functions.
- Nested function declarations.
- Function overloading.
- Named arguments or default parameters.
- Implicit CASE fall-through.
- BREAK from a SWITCH.
- Jumping between caller and callee loop scopes.
- Arbitrary code execution or a runtime.
