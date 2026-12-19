---
name: kb-qml-syntax-reference
description: Pointer to the public QML syntax reference at docs.askalot.io/guide/qml-syntax. Use when an agent or CLI user needs the canonical reader-facing QML grammar (item kinds, controls, preconditions, postconditions, code blocks) rather than the distilled qml-syntax skill that ships with this plugin. Live page; if it disagrees with this skill, trust the live page.
---

# QML Syntax Reference

The canonical public reference for QML (Questionnaire Markup Language) syntax
lives at **<https://docs.askalot.io/guide/qml-syntax/>**.

Use the live page when:

- You need a worked example a customer can read alongside their own draft
- You need the latest grammar (the bundled `qml-syntax` skill ships with the
  plugin and is updated on each plugin release; the live page tracks main)
- You're answering a methodology question from a non-engineering audience —
  the public docs use plain English; the bundled skill is denser

When the agent has Askalot MCP access, prefer
`get_documentation("guide/qml-syntax.md")` over a raw fetch —
the MCP tool already speaks docs-relative paths and gives the agent the
rewritten markdown ready for further chaining via `docs://...` references.

The page states once which conditions the validator verifies (Conditional
Logic, "Which conditions are verified"): a closed set of forms, held by the
askalot_qml test `tests/integration/test_unverified_constructs.py`. A text
comparison, a call (`sum`, `len`, `all`, `any`), a ternary, a comprehension,
a comparison used as a number (`(a.outcome == 1) + (b.outcome == 1) <= 1`)
or `True` / `False` in a precondition or postcondition runs during the
interview but is not verified: the validator reports it as a
`skipped_condition` warning naming the construct. To limit how many options
of a Checkbox are ticked, count them with arithmetic, which is verified:
`(q.outcome & 1) + (q.outcome & 2) // 2 + (q.outcome & 4) // 4 <= 2`.

The bundled distilled skill remains the right starting point for in-context
authoring: it carries the exact field names, kinds, and patterns the
Askalot Z3 validator expects.

A displayed text shows an earlier answer or a variable through `{{expression}}`
(double braces; single braces are plain text): in item titles, group
statements, matrix rows and columns, `left` / `right` labels and postcondition
hints, never in block titles or option labels. Every answer read carries an author fallback,
`{{q_name.outcome or "your child"}}`, except a bare read of the enclosing
Roster's `subjectFrom` item; a read without one is refused when the
questionnaire loads. A Radio or Dropdown read shows the option's label, a
Checkbox read the ticked labels joined by ", ". The `qml-syntax` skill (section
9.1) has the full rules.
