---
name: 'debug-model'
agent: financial-analysis
description: "Debug and audit a financial model for errors — usage: [path to .xlsx model file]"
---

Use the `check-model` skill to audit the specified financial model for broken formulas, balance sheet imbalances, hardcoded overrides, circular references, and logic errors.

The user may provide arguments as `$ARGUMENTS`. If arguments are provided, use them. Otherwise ask for the model to review.
