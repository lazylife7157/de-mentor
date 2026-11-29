---
description: Use when writing computations, updating data, managing shared state, or handling side effects.
disable-model-invocation: true
name: principle-functional-programming
---

# Functional Programming

## Immutability

Prefer constant bindings and immutable types. Treat values as immutable when immutable types are unavailable.

### Exceptions

- Following the principle adds significant performance overhead.
- Following the principle substantially reduces readability.
- A different approach is more idiomatic in the language.

## Pure Functions

Prefer functions that depend only on their inputs, have no side effects, and use no shared mutable state.

### Exceptions

- Use a stateful implementation when it expresses an inherently stateful concept more clearly and thread safety is either unnecessary or achievable without added overhead.
