---
name: qml-syntax
description: Use when generating, validating, or debugging QML questionnaire YAML. Covers all item types, controls, preconditions, postconditions, codeBlocks, and block structure.
---

# QML (Questionnaire Markup Language) Creation Guide

## Design Philosophy: Axiomatic Approach

QML uses an **axiomatic approach** to questionnaire design. Instead of manually constructing control flow and dependency graphs, you declare **constraints** (preconditions and postconditions) and let the SMT solver (Z3) verify consistency automatically.

**Think declaratively, not imperatively:**
- Define **what** must be true (postconditions), not **how** to enforce it
- Define **when** a question applies (preconditions), not **how** to navigate to it
- Define **valid values** for each answer (ranges or label sets), not **how** to validate input
- The Z3 solver automatically checks reachability, constraint satisfaction, and logical consistency

This lowers cognitive load: focus on translating requirements into constraints. The solver handles the rest.

## QML Overview

QML is a YAML-based markup language for creating formally verified survey questionnaires. All code blocks are statically analyzed by a Z3 SMT solver for reachability, constraint satisfaction, and logical consistency. This means **only the Python subset that Z3 can reason about** should be used in code blocks — features that work at runtime but are invisible to the solver undermine the formal verification model.

## Contents

The details are in files beside this one. Read each one **before** you write what it covers:

| File | Read it when you write |
|---|---|
| [`controls.md`](controls.md) | an `input` block: every control's keys and outcome (§4.1 to §4.8) |
| [`rating-scales.md`](rating-scales.md) | any rating question: the `scale` declaration, codes, out-of-scale answers (§4.10) |
| [`unanswered-answers.md`](unanswered-answers.md) | a condition that reads an item with a gate of its own, or excludes an answer with `!=` or `not in` (§5.1) |
| [`code-and-variables.md`](code-and-variables.md) | a `codeInit`, a `codeBlock` or a condition with arithmetic: what is proven, what only runs, what is refused (§6) |
| [`block-kinds.md`](block-kinds.md) | a `count`-capped Group or a Roster, with `subjectFrom` (§2b) |
| [`matrix-constraint-patterns.md`](matrix-constraint-patterns.md) | a check over a matrix: totals, symmetry, ranking |
| [`complex-types.md`](complex-types.md) | worked examples of a QuestionGroup and a MatrixQuestion with conditions over their answers (§9.3) |
| [`displayed-text.md`](displayed-text.md) | text that shows an earlier answer, `{{q_name.outcome or "your child"}}` (§9.1) |
| [`patterns.md`](patterns.md) | a whole questionnaire: requirements to questions, screen-out, scoring, pitfalls, a complete example (§7 to §9.2) |

The files this skill names sit beside the SKILL.md of the skill that holds them; when one is not there, read it with the Askalot connector's `get_skill_reference` tool, passing `<skill>/<file>` (`qml-syntax/rating-scales.md`, `survey-design/standard-scales.md`). When the connector does not serve a `qml-syntax` file (a server older than this plugin), read `guide/qml-syntax.md` with its `get_documentation` tool instead.

## Core Structure

### 1. Root Structure
Every QML file begins with:
```yaml
qmlVersion: "2.0"
questionnaire:
  title: "Your Questionnaire Title"
  blocks:
    - # Block definitions
```

`qmlVersion` declares the minimum schema version the file needs; the loader refuses a
file whose major version differs from the supported one (2).

**Ids.** Conditions and codeBlocks read an item by its id (`<id>.outcome`) from anywhere
in the file, so give every item an id unique across the whole file. An item id is a
Python identifier: letters, digits and underscores, not starting with a digit, and
neither a Python keyword nor a built-in or module name (`sum`, `len`, `math`); the ids
`codeInit` and `__init__` are reserved. The loader refuses any other id (`q-1`, `1`).

### 2. Blocks - The Primary Organization Unit
A block has three jobs:

1. **Grouping** — a topical section of related items.
2. **Branching** — one guard for a run of items: the block-level `precondition` gates every item in the block.
3. **Repetition** — `kind: Roster` asks its items once per selected entity (see 2b).

**The branching rule:** a run of two or more items that share one guard belongs in its own block carrying that guard; an item keeps its own precondition only for what is specific to it. Never copy one predicate onto every item of a run.

Items within a block can depend on each other, but cross-block dependencies should be minimized for better maintainability and clearer survey flow.

```yaml
blocks:
  - id: b_demographics
    title: "Demographic Information"
    items:
      - # Item definitions
```

**Best Practices for Blocks:**
- Use meaningful block IDs that describe the section (e.g., `b_demographics`, `b_preferences`, `b_satisfaction`)
- Group thematically related questions together
- Give each branch its own block carrying the branch's guard
- Keep dependencies within blocks whenever possible
- Consider blocks as logical survey sections or pages

**A block can carry its own `precondition` and `postcondition`.** A block-level
`precondition` gates every item in the block (it is AND-ed with each item's own
precondition at evaluation time, and the Z3 builder composes them the same way). It is
the sanctioned way to make a whole section depend on an earlier answer — an optional
module gated on a core item, a renter-costs block gated on tenure — without repeating the
gate on every item. A block-level `postcondition` is evaluated before each inner item's
own postconditions. Read `qml-preconditions` ("Hoisting Shared Gates") for when to hoist
a gate to the block and when to factor gated items into their own block.

The guard reads only outcomes and variables produced **before** the block. A block guard
is re-checked before every item, so one on a variable a codeBlock inside the same block
assigns changes mid-block, and once two items write it the publish gate reports a
dependency cycle. Place a guarded block after the block that produces its gate: a guard
that reads an item written later in the file is a `file_order_conflict` error, which
blocks publishing; reorder the file as the validation answer's `proposed_order` shows. QML
blocks do not nest; a branch inside a branch is a block guard plus an item precondition,
or a further sibling block. A Roster can carry a guard too: false skips the whole loop.

```yaml
- id: b_renter_costs
  title: "Renter Costs"
  precondition:
    - predicate: q_tenure.outcome == 3   # only renters see this whole block
  items:
    - id: q_monthly_rent
      kind: Question
      title: "What is the monthly rent?"
      input:
        control: Editbox
        min: 1
        max: 99999
```

### 2b. Block Kinds

Every block has a `kind`. Two kinds exist; `kind` is optional and defaults to `Group`:

| Kind | Description |
|------|-------------|
| `Group` | Default (omit `kind` for this). Asks each in-scope item once, in file order (the order written). Optional `count: N` (positive integer literal) caps the block to the first N eligible items — a deterministic first-N cap, not random selection. |
| `Roster` | Repeat inner items per set bit in an `iterateOver` integer bitmask. Required: `iterateOver` (Python expression → non-negative int bitmask) and `labels` (map of power-of-2 keys to display strings). Optional: `subjectFrom` (the id of an inner or earlier-Roster item whose answer becomes the iteration's displayed subject). |

**`count` is a deterministic first-N cap.** The block walks its items in file order; an item whose precondition is true consumes a slot, an item whose precondition is false is a free pass, and the draw stops once `count` slots are filled or the pool is exhausted. There is no randomness — the same answers always yield the same asked set. Inner items of a `count`-capped Group **must be independent** (no inner item may depend on another inner item of the same Group); a Group without `count` may contain inner dependencies. `count` applies only to `Group` — a Roster must not declare it.

**Static validation (Z3) is kind-aware:**
- Roster unrolls per label-key into bit-guarded copies.
- A `count`-capped Group marks each inner item conditionally-present (an item beyond the cap is not dead code). A Group without `count` emits its items unconditionally.
- An item of a Roster or a capped Group is never ALWAYS, and one whose own precondition no answer satisfies is an `unreachable_item` error, as anywhere.

**Reading a Roster** (examples and `subjectFrom` in `block-kinds.md`). Inside the Roster, `q.outcome` is the current iteration's answer. Outside it, read one
iteration by its label key, `q.outcomes.get(4, 0)` (runtime only, reported as
`skipped_condition`).

### 3. Items - The Question Types

QML supports four kinds of items. `title` is optional in the schema; give every item one.

#### 3.1 Comment (Information Display)
Used for instructions or informational text:
```yaml
- id: q_intro
  kind: Comment
  title: "Please answer the following questions honestly."
```

#### 3.2 Question (Single Response)
For individual questions with scalar outcomes:
```yaml
- id: q_age
  kind: Question
  title: "What is your age?"
  input:
    control: Editbox
    min: 18
    max: 120
```

#### 3.3 QuestionGroup (List of Related Questions)
For multiple questions sharing the same response format. The outcome is a list of integers (a list of `[low, high]` pairs for a Range control):
```yaml
- id: q_satisfaction_aspects
  kind: QuestionGroup
  title: "How satisfied are you with each of the following?"
  questions:
    - "Customer service"
    - "Product quality"
    - "Delivery speed"
  scale:
    polarity: bipolar
    points: 5
  input:
    control: Radio
    labels:
      1: "Very dissatisfied"
      2: "Somewhat dissatisfied"
      3: "Neither satisfied nor dissatisfied"
      4: "Somewhat satisfied"
      5: "Very satisfied"
```

A rating battery declares its scale once (§4.10); the declaration and the
labels apply to every statement.

#### 3.4 MatrixQuestion (Grid of Responses)
For questions with row/column structure. The outcome is a table of integers (a table of `[low, high]` pairs for a Range control).

For checks over a matrix (symmetry, a fixed sum, ranking) see [`matrix-constraint-patterns.md`](matrix-constraint-patterns.md).

```yaml
- id: q_language_proficiency
  kind: MatrixQuestion
  title: "Rate language proficiency for family members"
  rows:
    - "English"
    - "Spanish"
    - "French"
  columns:
    - "Mother"
    - "Father"
    - "Sibling"
  input:
    control: Radio
    labels:
      0: "None"
      1: "Basic"
      2: "Intermediate"
      3: "Fluent"
```

#### 3.5 External items (`external: true`)
When a gate depends on a value no question collects (a sample-file flag, a prior-wave
answer, a split-ballot group), declare it as an ordinary Question with `external: true`.
The platform tries to pre-answer it from the respondent's record when the interview
reaches it, so its conditions may read earlier answers
(the source is mapped per campaign, outside the QML); with no usable value the item is
asked like any other. Z3 treats it exactly as the same item without the flag. Use this
instead of a bare undefined name or a `codeInit` constant nothing reassigns, both of
which the validator reports as errors (§6.7).
```yaml
- id: q_rotate_out
  kind: Question
  title: "Is this respondent rotating out this wave?"
  external: true
  input:
    control: Radio
    labels:
      0: "No"
      1: "Yes"
```

### 4. Input Controls

Every Question, QuestionGroup, and MatrixQuestion needs an `input` block; a Comment takes none. The properties depend on the control type, and the loader refuses a key the control does not declare:

- **Range-based controls** (Editbox, Slider, Range): require `min` and `max`. An Editbox / Slider answer outside them, or with a decimal part, is refused at submit; `min`, `max` and a Slider's `step` are integers and an Editbox takes no `step`, so scale a decimal quantity (cents, not euros)
- **Label-based controls** (Radio, Dropdown, Checkbox): require `labels` mapping integer keys to display text. A Radio or Dropdown that is a rating scale also declares its structure with `scale` (§4.10)
- **Switch**: takes `on` and `off` display text. The schema does not require them, but always write both (§4.1)

**`default` is a hint, never an answer.** The renderer shows it — a marked
Radio option, the Dropdown's placeholder, the Editbox's placeholder, the resting
position of a Slider thumb or the two Range thumbs (a Range `default` is a pair
of whole numbers `[low, high]`) — but records nothing until the respondent
interacts: Next on an untouched item stores no answer (`None`). So do not use
`default` to make an item "pre-answered", and do not rely on it to satisfy a
postcondition; a required answer is a postcondition's job, and "none of these"
is a declared option, not an untouched Checkbox. A `default` must also sit inside the
item's answer domain (a label key, between `min` and `max`, a Range pair with
`min <= low <= high <= max`): a default no answer could match does not load.

The outcome of each control, in short (keys and examples in `controls.md`):

- **Switch**: `1` for `on`, `0` for `off`. Write the keys `on` / `off`, never leave them out.
- **Radio, Dropdown**: the chosen label key.
- **Checkbox**: the sum of the ticked keys, so every key is a power of 2; test one option
  with `q_x.outcome & 4 > 0`.
- **Editbox, Slider**: a whole number between `min` and `max`.
- **Range**: a pair; read `q.outcome.low` and `q.outcome.high`, never an index, with no
  `is not None` guard.
- **Textarea**: text. A condition may read only whether it was answered,
  `t.outcome is not None`.

#### 4.9 Choosing the Right Control

| Use Case | Control | Value Definition |
|---|---|---|
| Yes/No binary choice | Switch | `on`/`off` labels |
| Precise number (age, children count) | Editbox | `min`/`max` range |
| Subjective rating (satisfaction, agreement, frequency, importance, likelihood, quality) | Radio or Dropdown with a declared `scale` (§4.10) | `scale: {polarity, points}` and one label per point |
| Magnitude on a numeric continuum (0-100 rating, a thermometer) | Slider | `min`/`max`/`step` range |
| Numeric interval (salary range, price range) | Range | `min`/`max`/`step` range |
| Multiple selection (hobbies, symptoms) | Checkbox | `labels` (power-of-2 keys) |
| Single selection, few options (2-5 items) | Radio | `labels` |
| Single selection, many options (6+ items) | Dropdown | `labels` |
| Open-ended text (verbatims, descriptions) | Textarea | optional `placeholder`/`maxLength`; string outcome; logic may read only whether it was answered |

**Special case — MatrixQuestion cells:**
- 2-3 options per cell: use **Radio** (fits in the grid)
- 4+ options per cell: use **Dropdown** (prevents horizontal overflow)

#### 4.10 Rating Scales (`scale`), in short

A Radio or Dropdown Question, QuestionGroup or MatrixQuestion whose options are a rating
scale declares the scale's structure beside `input`, and the file says
`qmlVersion: "2.9.0"`. The item in §3.3 shows one. Read `rating-scales.md` before you
write any.

- **You write every label**, one per point; the engine never reads what a label says.
- **Code the points from the negative or low end to the positive or high end**, from
  `start` (0 or 1). Nothing checks this. `order: descending` changes only the display.
- **An answer coded above the range is out of scale** ("Don't know"): shown apart, counted
  as answered, missing in every measure. A condition on such an item names its points
  (`q.outcome in (4, 5)`).

### 5. Conditional Logic

#### 5.1 Preconditions (When to Show Items)
Control item visibility based on previous responses or variables:

```yaml
- id: q_children_count
  kind: Question
  title: "How many children do you have?"
  precondition:
    - predicate: q_has_children.outcome == 1
  input:
    control: Editbox
    min: 1
    max: 10
```

**Complex Preconditions:**
```yaml
precondition:
  - predicate: q_age.outcome >= 18 and q_marital_status.outcome == 2
  - predicate: employment_status == 1  # A variable holding a whole-number code
```

**An item that was not asked has an outcome of `None`.** Equality works (`None == 1` is
false, `None != 1` is true); an ordering or arithmetic on it raises, and a precondition
that raises **hides its item** from everyone who skipped the one it reads. The validator
reports it as `none_unsafe_reference`. Guard the read, first in the condition
(`q_x.outcome is not None and (q_x.outcome >= 18)`), or repeat the other item's own gate
when the two belong to one branch.

**An item that was shown and left blank is unknown, not "different".** `q_x.outcome != 1`
does not admit that respondent; write `q_x.outcome is None or q_x.outcome != 1` when it
should. The full rules for both cases are in `unanswered-answers.md`.

#### 5.2 Postconditions (Validation After Response)
Ensure data consistency and cross-item validation. A postcondition relates the answer
just given to other answers or to the item's own domain; the respondent is asked to
correct the answer until every predicate holds.

**A postcondition fails the OPPOSITE way from a precondition.** Returning false is what
refuses the answer, so a postcondition the engine cannot evaluate must let the
respondent through — the answer is accepted *unchecked* and the survey is recorded
`critical`, which excludes it from dataset extraction. An unguarded ordering against a
may-be-unasked item therefore costs the whole row, not one item. Write the guard as
`is None`, which reads as "the rule does not apply":

```yaml
postcondition:
  - predicate: q_dx_age.outcome is None or q_age.outcome >= q_dx_age.outcome
    hint: "Your age cannot be less than your age at diagnosis"
```

**A postcondition that admits only one answer is not validation — it is a gate that
ends the interview.** `q_consent.outcome == 1` on a yes/no item means a *No* can never be
submitted: the respondent is stuck, the survey never completes, and the *No* is not in
the data. If the research question wants to count the people who answer *No* (how many
merchants are out of scope, how many applicants decline), a mandated-answer postcondition
makes that count unobservable. Use routing instead — accept the answer, gate what follows
on it with a block-level precondition, and close with a screen-out Comment (see the
Screen-Out Routing pattern, §7.3b in `patterns.md`). Reserve postconditions for **consistency**: relations
between answers (children ≤ household size, sentenced implies convicted) and bounds the
control cannot express.

```yaml
- id: q_income_contributors
  kind: Question
  title: "How many household members contribute to income?"
  postcondition:
    - predicate: q_income_contributors.outcome <= q_household_size.outcome
      hint: "Contributors cannot exceed household size"
  input:
    control: Editbox
    min: 1
    max: 10
```

Do not restate the control's own bounds as a postcondition (`>= 1` beside `min: 1`): the
control already enforces them, and the validator reports `duplicate_input_bound`. Write
each `hint` so the respondent can tell what to correct ("Contributors cannot exceed
household size", not "Invalid input").

**An invented check is marked `invented: true`** (schema 2.7.0). A questionnaire
import writes it on a postcondition the source did not state as a hard rule (a soft
edit, or a check derived from an interviewer instruction such as "probe if hours >
80"), so the researcher can confirm or change it. It is author metadata only: the
survey, Z3 and the publish gate treat the check exactly like an unmarked one, and
respondents and translators never see it. Only postconditions take the key. Never add
it when writing QML yourself; remove it once the researcher has confirmed the check.

```yaml
postcondition:
  - predicate: q_hours.outcome <= 80
    hint: "More than 80 hours a week: please check the number"
    invented: true
```

### 6. Code Blocks and Variables, in short

- **Reference `q_item.outcome` directly.** Create a variable only to accumulate, derive from
  several answers, classify, or consolidate exclusive producers. Every variable has a
  `codeInit` value, a `codeBlock` that assigns it and a condition or codeBlock that reads it;
  a missing producer (`frozen_variable`, `undefined_name`) is an error.
- **Variables are global**, and hold a value only once a codeBlock that assigns them has run.
- **An item runs in this order**: precondition, answer, postcondition, codeBlock. So a
  postcondition sees the values from before its own item's codeBlock.
- **Write only what the validator proves**: whole numbers, `+ - *`, `//` and `%` by a
  positive literal, comparisons, `in` a literal list, `and` / `or` / `not`, `if` / `elif` /
  `else`, `int(<comparison>)`, `abs`, `sum([...])`. No text values, loops, `len`, `min`,
  `max` or method calls: they run and prove nothing. Code a routing key as a number
  (`track = 1`), never as text.
- **Imports, function definitions and fractions do not load.**

Read `code-and-variables.md` before you write any codeBlock.

### 10. Testing and Validation Guidelines

When creating QML questionnaires, ensure:

1. **All paths are reachable**: Test that every question can be reached through at least one valid response path
2. **Postconditions are satisfiable**: Verify that validation rules don't create impossible situations
3. **Variables are initialized**: Ensure all variables used in conditions are defined in codeInit or prior code blocks
4. **Value definitions are correct**: Check that min/max make sense for range controls, and label keys are valid integers for selection controls
5. **Variable producers before consumers**: Items that set a variable (via response or codeBlock) must appear before items whose preconditions or postconditions reference that variable. Blocks are displayed in their defined order, but items within a block are ordered by dependency topology — items at the same dependency level have no guaranteed order, so a conditional item never inherits a sibling item's precondition: it is gated by its own complete condition, from the block guard it sits under, its own precondition, or both
6. **Labels are complete**: All referenced label keys must be defined in the labels map

## Summary

When creating QML questionnaires, think declaratively:
1. **Declare constraints, not flow** - Preconditions and postconditions define the logic; the Z3 solver verifies consistency
2. **Always define valid values** - `min`/`max` for range-based controls, `labels` for selection controls, plus a declared `scale` on a rating question (§4.10)
3. **Use preconditions** - Define when a question applies, not how to navigate to it
4. **Use postconditions for consistency, routing for eligibility** - A postcondition relates answers; one that admits a single answer ends the interview and hides the answer you wanted to count
5. **Choose the right control** - Match the UI to the data type (§4.9)
6. **Keep code blocks Z3-verifiable** - Only use the supported Python subset (§6.4 in `code-and-variables.md`; no loops, `len`, `min`/`max` or method calls)
7. **Gate sections at the block** - A later block that depends on an earlier answer carries one block-level precondition; item-level gates stay beside the item they depend on
8. **Provide helpful hints** - Make postcondition messages user-friendly
