---
description: Use when facts, rules, or values are shared across artifacts, repeated in multiple places, or used to derive other values.
disable-model-invocation: true
name: principle-single-source-of-truth
---

# Single Source of Truth

Keep one authoritative source for each fact or rule. Derive dependent values from that source and route updates through it.

Apply this wherever the same fact or rule appears across code, data, configuration, tests, or documentation.

Derive test expectations from the specification or user request, independently of the implementation under test.
