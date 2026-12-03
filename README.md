# LogiPrompt

**A lightweight, human-readable instruction protocol for everyday work with AI coding agents.**

LogiPrompt aims to make prompts more predictable for models that struggle with ambiguous conversational requests, while avoiding rigid forms and unnecessary prompt overhead.

It uses a small, fixed vocabulary and optional programming-inspired control flow. Most everyday requests need only `TASK` and `GOAL`.

> **Status:** 0.2.0 — experimental draft. The protocol has not yet been validated systematically across models. Examples illustrate intended semantics; they are not compatibility guarantees.

## What it looks like

```text
TASK: FIX
GOAL: Correct the cart total when a product's price changes.
AUTONOMY: NORMAL
CHECK:
Test unchanged prices, changed prices and repeated cart updates.
OUTPUT:
Summarise the cause, changed files and checks performed.
```

You do not need to fill every field. Add structure only when it prevents a likely misunderstanding.

## Core ideas

- **Fixed vocabulary:** canonical field names and control-flow keywords reduce terminology drift.
- **Bounded autonomy:** the agent may discover directly related files and make necessary supporting changes without treating an initial file reference as a whitelist.
- **Outcome first:** describe the result, not an assumed list of files or implementation steps.
- **Optional logic:** conditions, loops, functions and switches are available when they genuinely improve clarity.
- **Evidence-based reporting:** the agent must distinguish checks actually run from checks not run, and findings from assumptions.

## OpenCode installation

LogiPrompt is distributed as an OpenCode HTTP skill catalog. Add the catalog URL to your global OpenCode configuration.

Typical Fedora/Linux configuration file:

`~/.config/opencode/opencode.jsonc`

Merge this property into the existing configuration (preserve all existing settings):

```jsonc
{
  "skills": [
    "https://raw.githubusercontent.com/chinmayghule/logiprompt/main/opencode/catalog/"
  ]
}
```

Restart or reload OpenCode so it discovers the catalog. Then invoke the skill explicitly in a prompt:

```text
@logiprompt

TASK: FIX
GOAL: Correct the cart total when a product's price changes.
```

The skill is configured with `opencode/autoinvoke: false`: it is not advertised to the model automatically on every step, but can be loaded explicitly with `@logiprompt`.

OpenCode caches HTTP catalog skills. When this repository changes, the catalog `version` is incremented so OpenCode knows to refresh the files.

Official OpenCode documentation:
- [Skills and HTTP catalogs](https://opencode.ai/docs/skills/)
- [Configuration](https://opencode.ai/docs/config/)

## Specification

The full protocol is split into reference files to keep the operational skill small:

1. [Getting started](opencode/catalog/logiprompt/references/01-getting-started.md)
2. [Language reference](opencode/catalog/logiprompt/references/02-language-reference.md)
3. [Control-flow reference](opencode/catalog/logiprompt/references/03-control-flow.md)
4. [Examples and recipes](opencode/catalog/logiprompt/references/04-examples.md)
5. [Specification and roadmap](opencode/catalog/logiprompt/references/05-specification-roadmap.md)
6. [Functions, switch and nesting](opencode/catalog/logiprompt/references/06-functions-switch-nesting.md)
7. [Best practices](opencode/catalog/logiprompt/references/07-best-practices.md)

The Notion project remains the human-oriented project workspace. This repository is the distributable source for OpenCode.

## Versioning

LogiPrompt uses MAJOR.MINOR.PATCH versioning:
- **MAJOR:** incompatible changes to reserved keywords, grammar or established semantics.
- **MINOR:** backward-compatible additions.
- **PATCH:** wording, corrections and examples without semantic changes.

Versions below 1.0.0 are experimental.

## Contributing and feedback

The most useful feedback is based on controlled comparisons: give the same everyday task to the same model with ordinary prose and with LogiPrompt, under the same repository context. Evaluate actual task understanding, scope discipline, file discovery, unnecessary edits and verification—not just how convincing the final explanation sounds.

Do not add syntax merely because a programming language supports it. Changes should solve a demonstrated communication problem.

## License

See [LICENSE](LICENSE).
