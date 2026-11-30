---
applyTo: "**"
---

# Personal project instructions

## Test readability preferences

These are flexible authoring preferences, not additional review rules. Apply them where they improve readability; do not report deviations alone as rule violations.

- Keep simple tests direct. For longer, multi-step tests, separate mock-response preparation from user interactions and assertions so the scenario is easy to follow.
- Extract descriptive helpers for substantial setup, repeated interactions, or related assertions when this makes the test read as a clear sequence of actions and outcomes. Keep helpers local to a test when only that test uses them.
- Use meaningful intermediate variables to distinguish initial, updated, and completed states rather than repeatedly repurposing an ambiguous variable.
- Add short comments before non-obvious helpers or scenario phases to explain their purpose, especially when distinguishing simulated backend responses from actual UI interactions.
- Keep assertions close to the state changes they verify, including inside interaction helpers. Do not hide the behaviour under test behind overly generic helpers.
- Prefer a short, readable loop that calls a named helper over a loop mixing data preparation, interactions, and detailed assertions. Do not add helpers, variables, or comments merely to follow a template.
