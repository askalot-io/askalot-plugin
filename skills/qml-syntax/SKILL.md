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

- §1 Root structure and ids · §2 Blocks, block guards · §2b Block kinds (`count`-capped Group, Roster)
- §3 Item kinds (Comment, Question, QuestionGroup, MatrixQuestion, external items)
- §4 Input controls (Switch, Radio, Checkbox, Dropdown, Editbox, Slider, Range, Textarea); §4.10 rating scales (`scale`)
- §5 Preconditions and postconditions, `None` rules
- §6 codeInit, codeBlocks, the verified Python subset, variable discipline
- §7 Patterns · §8 Pitfalls · §9 Conditional messages, branching, QuestionGroup aggregation · §10 Pre-validation checks · complete example
- Reference files beside this one: [`matrix-constraint-patterns.md`](matrix-constraint-patterns.md) (matrix postcondition patterns), [`complex-types.md`](complex-types.md) (QuestionGroup / MatrixQuestion examples)
- The files this skill names sit beside the SKILL.md of the skill that holds them; when one is not there, read it with the Askalot connector's `get_skill_reference` tool, passing `<skill>/<file>` (`qml-syntax/complex-types.md`, `survey-design/standard-scales.md`).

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
- A `count`-capped Group marks each inner item conditionally-present (any item beyond the cap is reachable, never dead code). A Group without `count` emits its items unconditionally.

#### Group with `count` example

```yaml
qmlVersion: "2.0"
questionnaire:
  title: "Knowledge Check"
  blocks:
    - id: question_pool
      kind: Group
      count: 3
      items:
        - id: q_topic_a
          kind: Question
          title: "Topic A question"
          input:
            control: Radio
            labels:
              1: "Correct"
              2: "Incorrect"
        - id: q_topic_b
          kind: Question
          title: "Topic B question"
          input:
            control: Radio
            labels:
              1: "Correct"
              2: "Incorrect"
        - id: q_topic_c
          kind: Question
          title: "Topic C question"
          input:
            control: Radio
            labels:
              1: "Correct"
              2: "Incorrect"
        - id: q_topic_d
          kind: Question
          title: "Topic D question"
          input:
            control: Radio
            labels:
              1: "Correct"
              2: "Incorrect"
```

With `count: 3`, the first 3 of the 4 independent items are asked in file order; the 4th is absent. An item whose precondition is false is skipped without consuming a slot. The four items are independent of one another, as a capped Group requires.

#### Roster example

```yaml
qmlVersion: "2.0"
questionnaire:
  title: "Meal Tracker"
  blocks:
    - id: meal_selection
      kind: Group
      items:
        - id: q_meals_eaten
          kind: Question
          title: "Which meals did you eat today?"
          input:
            control: Checkbox
            labels:
              1: "Breakfast"
              2: "Lunch"
              4: "Dinner"

    - id: per_meal
      kind: Roster
      iterateOver: q_meals_eaten.outcome
      labels:
        1: "Breakfast"
        2: "Lunch"
        4: "Dinner"
      items:
        - id: q_satisfaction
          kind: Question
          title: "How satisfied were you?"
          input:
            control: Slider
            min: 1
            max: 5
```

#### Roster subject: `subjectFrom`

Each Roster iteration is shown under its `labels` entry ("Person 2", "Lunch"). When the
respondent names the subject themselves — a household member, a product, an employer —
declare `subjectFrom: <item id>` and the iteration is titled with that item's
answer once it is given, falling back to the static label until then. The item it names
must carry an outcome (a Question, typically a Textarea for a name) and be an inner item
of this Roster, or of an earlier Roster that has every one of this Roster's label keys
(`qmlVersion: "2.11"`): ask the household's names once, and let each later Roster point
`subjectFrom` at that same item. Any other target (a Comment, an item outside a Roster,
a later Roster, one lacking a label key) is reported as `roster_subject_not_answerable`,
because an iteration without a subject silently shows its static label.

```yaml
- id: b_household_members
  kind: Roster
  iterateOver: person_mask
  subjectFrom: q_member_name
  labels:
    1: "Person 1"
    2: "Person 2"
    4: "Person 3"
  items:
    - id: q_member_name
      kind: Question
      title: "What is this person's name?"
      input:
        control: Textarea
    - id: q_member_age
      kind: Question
      title: "How old is this person?"
      input:
        control: Editbox
        min: 0
        max: 120
```

`iterateOver` may name a Checkbox outcome directly or a bitmask variable a codeBlock
derives (for example, widening a head-count into `person_mask`); either way the labels
must cover every bit the mask can set.

Inside the Roster, `q.outcome` is the current iteration's answer. Outside it, read one
iteration by its label key: `q.outcomes.get(4, 0)` (the key is absent when that
iteration did not run, so `q.outcomes[4]` raises and skips the reading item). Such a
read is enforced at runtime only and reported as `skipped_condition`.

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

For structural postcondition patterns specific to matrices — symmetry, fixed-sum
allocation, and ranking/distinctness — see [`matrix-constraint-patterns.md`](matrix-constraint-patterns.md).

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

#### 4.1 Switch (Binary Choice)
```yaml
input:
  control: Switch
  on: "Yes"
  off: "No"
  default: 0  # Optional, not rendered: a Switch starts on neither side
```

The outcome is `1` for `on` and `0` for `off`. `on`/`off` is the spelling the JSON
schema declares. YAML reads the keys `on`/`off`, `yes`/`no` and `true`/`false` all as
booleans, and the loader maps every one of them back to `on`/`off`, so a file you are
editing may spell them `true:`/`false:`; write `on`/`off` in new files. Never leave a
Switch without labels: it loads, but renders as a bare toggle and the respondent cannot
tell which way is "yes".

#### 4.2 Radio (Single Selection)
```yaml
input:
  control: Radio
  labels:
    1: "Option 1"
    2: "Option 2"
    3: "Option 3"
  default: 1  # Optional hint: must be a key from labels
```

#### 4.3 Checkbox (Multiple Selection)
```yaml
input:
  control: Checkbox
  labels:
    1: "Option A"   # Binary value: 1
    2: "Option B"   # Binary value: 2
    4: "Option C"   # Binary value: 4
    8: "Option D"   # Binary value: 8
  default: 0  # Optional, not rendered: every box starts unticked
```

The outcome is the sum of the ticked keys (a bitmask), so every key is a positive power
of 2; the loader refuses any other key. Test one option with a literal mask,
`q_x.outcome & 4 > 0` ("Option C is ticked", verified by Z3); `q_x.outcome == 4` means
Option C and nothing else. To limit how many options are ticked, count them with
arithmetic, which is verified:
`(q_x.outcome & 1) + (q_x.outcome & 2) // 2 + (q_x.outcome & 4) // 4 + (q_x.outcome & 8) // 8 <= 2`.
Adding bit tests up as numbers (`(q_x.outcome & 1 > 0) + (q_x.outcome & 2 > 0) <= 2`)
runs but is not verified (`skipped_condition`).

#### 4.4 Dropdown (Single Selection from List)
```yaml
input:
  control: Dropdown
  labels:
    1: "High School"
    2: "Bachelor's Degree"
    3: "Master's Degree"
    4: "Doctorate"
  left: "Education:"  # Optional prefix
  right: ""           # Optional suffix
```

#### 4.5 Editbox (Numeric Input)
```yaml
input:
  control: Editbox
  min: 0
  max: 100
  left: "I am"
  right: "years old"
  default: 25  # Optional hint: must be between min and max
```

#### 4.6 Slider (Visual Range Selection)
```yaml
input:
  control: Slider
  min: 0
  max: 10
  step: 1
  default: 5
  labels:
    0: "Not at all"
    5: "Somewhat"
    10: "Extremely"
```

#### 4.7 Range (Interval Selection)
Captures a min-max interval from the respondent. The outcome is a two-item list
`[low, high]` with `min <= low <= high <= max`; a `default`, if given, is a pair too.
```yaml
input:
  control: Range
  min: 0
  max: 1000
  step: 50
  left: "$"
  right: ""
  default: [200, 600]
  labels:
    0: "$0"
    500: "$500"
    1000: "$1000"
```

Read the ends by name — `q.outcome.low` is the low end, `q.outcome.high` the high end;
in a Range MatrixQuestion, `m.outcome[j][k].low` / `m.outcome[j][k].high` with literal
indices. There is no index form: `q.outcome[0]` fails at runtime, and so does comparing the answer with a list (`q.outcome == [2, 8]`). A codeBlock sets a
Range answer with a pair, `q.outcome = [low, high]`:
```yaml
precondition:
  - predicate: q_price_range.outcome.high - q_price_range.outcome.low <= 100
```

- **No `is not None` guard.** An unanswered Range leaves the condition undecided at
  runtime (a precondition skips its item), and a guard reads the bare pair, which
  the validator cannot model — the whole condition would become a `skipped_condition`.
- **Verified vs runtime-only.** Z3 proves conditions over `q.outcome.low` / `.high` of a
  Range Question (also inside a Roster or a capped Group) and over the ends of a Range
  matrix cell, and over `qg.outcome[i].low` / `.high` of a Range QuestionGroup (literal
  `i`). A bare `q.outcome` read of a Range (e.g. `q.outcome > 5`) and a positional read
  (`qg.outcome[i][0]`) are applied at runtime only and reported as `skipped_condition` warnings.

#### 4.8 Textarea (Free Text)

Captures open-ended text. The outcome is a **string**, not an integer, and Z3 has no
model of what the text says, so no precondition, postcondition or codeBlock may compare
or compute on a Textarea's content. Whether it was answered is the one thing logic may
read: `t.outcome is not None` (for an "Other, specify":
`q.outcome != 96 or t.outcome is not None`).

```yaml
input:
  control: Textarea
  placeholder: "Describe your experience in your own words"  # Optional
  maxLength: 500  # Optional: maximum characters
```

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

#### 4.10 Rating Scales (`scale`, schema 2.9.0)

A Radio or Dropdown **Question, QuestionGroup or MatrixQuestion** whose options
are a rating scale declares the scale's structure with one `scale` key on the
Item, beside `input`. No other kind or control can. In a QuestionGroup or
MatrixQuestion it applies to every statement or cell. Write
`qmlVersion: "2.9.0"` in a file that declares one.

```yaml
scale:
  polarity: bipolar    # required: bipolar or unipolar
  points: 5            # required: a whole number from 2 to 101
  start: 1             # optional: 0 or 1; the default is 1
  order: descending    # optional: show the highest code first
```

The declaration states structure and nothing else. **You write every label**
in `input.labels`, one per point, and the engine never reads what a label
says. What the item measures, which polarity and length fit it, and the
standard wording are in the `survey-design` skill, `standard-scales.md`: read
it before you write the labels.

**Codes.** The points are coded `start` to `start + points - 1`, from the
negative or low end to the positive or high end: "Strongly disagree" = 1 and
"Strongly agree" = 5; "Never" = 1 and "Always" = 5. Nothing checks the
direction, so it is yours to get right: every quality measure and scale score
assumes it. Never code the positive end 1.

**Polarity.** A bipolar scale has two opposite sides. With an odd `points` its
middle code is the midpoint, the codes below it are the negative side and the
codes above it the positive side; with an even `points` the lower half is
negative, the upper half positive, and there is no midpoint. A unipolar scale
runs from none to the most and has no midpoint and no sides.

A bipolar five-point item:

```yaml
- id: q_remote_work
  kind: Question
  title: "Working from home makes me more productive."
  scale:
    polarity: bipolar
    points: 5
  input:
    control: Radio
    labels:
      1: "Strongly disagree"
      2: "Disagree"
      3: "Neither agree nor disagree"
      4: "Agree"
      5: "Strongly agree"
```

**A 0 to 10 item** has 11 points and starts at 0. Every point needs a label,
so write the number on the points between and the anchor with the number on
the two ends:

```yaml
- id: q_recommend
  kind: Question
  title: "How likely are you to recommend us to a friend or colleague?"
  scale:
    polarity: unipolar
    points: 11
    start: 0
  input:
    control: Radio
    labels:
      0: "0 - Not at all likely"
      1: "1"
      2: "2"
      3: "3"
      4: "4"
      5: "5"
      6: "6"
      7: "7"
      8: "8"
      9: "9"
      10: "10 - Extremely likely"
```

**Out-of-scale answers.** A label whose code is above the scale's range
("Don't know", "Does not apply", "Prefer not to say") is an out-of-scale
answer. Nothing else declares it: you pick the code and the wording, and use
the same code for the same meaning through the questionnaire. It is shown
after the points, set apart from them, whatever the order. It counts as
answered (completeness, nonresponse), and it is missing in every quality
measure, reliability figure, scale score and statistical export.

```yaml
- id: q_support
  kind: Question
  title: "How satisfied are you with our customer support?"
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
      8: "Did not use"
```

**Display order.** `order: descending` shows the highest code first. The codes
do not change: the respondent sees "Always" first and choosing it still
stores 5. Conditions and codeBlocks read the codes, never the position.

```yaml
- id: q_seatbelt
  kind: Question
  title: "How often do you wear a seat belt when you drive?"
  scale:
    polarity: unipolar
    points: 5
    order: descending
  input:
    control: Radio
    labels:
      1: "Never"
      2: "Rarely"
      3: "Sometimes"
      4: "Often"
      5: "Always"
```

**What the loader refuses**, naming the item and the codes:

- a point in the range with no label (labels 1 to 4 on a five-point scale)
- a label whose code is below `start` (a label at 0 on a scale starting at 1)
- a label key that is not a whole number
- `points` below 2 or above 101 (a 0 to 100 scale is the widest)
- a `default` that is not one of the points (an out-of-scale code is never a default)
- a `scale` on any control other than Radio or Dropdown
- any key under `scale` other than `polarity`, `points`, `start` and `order`

**Ordering an item that has out-of-scale answers.** Their codes sit above
every point, so `q_support.outcome >= 4` also admits "Did not use" (8) and
draws an `ordered_comparison_with_out_of_scale` warning (never blocking).
Name the points you mean:

```yaml
precondition:
  - predicate: q_support.outcome in (4, 5)
```

A bounded form that leaves them out (`q_support.outcome >= 4 and
q_support.outcome <= 5`, or `4 <= q_support.outcome <= 5`) means the same and
draws no warning. Equality (`q_support.outcome == 4`) never warns.

**Translations.** Every label of a declared scale, out-of-scale answers
included, is a translation key like any other label.

**Not in QML.** A Slider or Range never declares a scale. QML states no
construct and no reverse keying: which items form a construct and which are
reverse-worded are analysis choices. The analyst builds a Gold scale score
from items that declare the same polarity, points and start, and ticks the
reverse-worded ones there. Code every item of a battery the same way.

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

**An item that was not asked has an outcome of `None`.** A predicate that reads the
outcome of an item whose own precondition was false sees `None`, not `0`. Equality
comparisons evaluate cleanly (`None == 1` is false, `None != 1` is true); an ordering
comparison (`q_x.outcome >= 18` with `q_x` unasked) and arithmetic (`q_x.outcome + 1`)
raise. A precondition that raises is treated as **unsatisfied**: the item is skipped and
a `degraded` warning is recorded. So the item you gated on a may-be-unasked item is
hidden from every respondent who did not answer the referenced one — not shown to
everyone, and not shown selectively; hidden, silently, for exactly the group you were
trying to reach.

The validator reports this as `none_unsafe_reference` (warning), naming both items.
Fix it by guarding the reference (`q_x.outcome is not None and (q_x.outcome >= 18)` —
parenthesised, because `and` binds tighter than `or`) or by
repeating the referenced item's own gate. The two differ: the guard leaves the owner
reachable wherever it was, while repeating the gate narrows the owner to the referent's
branch. Guard when the owner should stay independently reachable; repeat the gate when
the two belong together. The guard costs no verification: the validator models whether
an item was answered, so `q_x.outcome is None` / `is not None` on a plain question is
proven like any other comparison, provided the guard comes before, and guards, every
other read of that outcome and of any variable in the condition (`X.outcome is not None
and …`, `X.outcome is None or …`; written anywhere else it is reported as
`skipped_condition`, and so is a None test on a variable; on a Roster or capped-Group
member or a Range item it is runtime-only; a QuestionGroup's `qg.outcome is not None` is
proven, §9.3). If
`q_pregnant` is asked only when
`q_sex.outcome == 2 and q_age.outcome <= 49`, an item gated on `q_pregnant.outcome != 1`
should repeat that gate rather than rely on `None != 1` happening to be true. This is the
same "no inheritance" rule `qml-preconditions` states for sibling items, applied across
gates.

The validator models a comparison that fails on `None` (ordering, arithmetic) where it
fails: the precondition is unsatisfied, the postcondition waived (its own item's missing
answer is refused instead). So its verdicts already
count the respondents who skipped the item; the guard (`q_x.outcome is not None and (…)`
in a precondition, `q_x.outcome is None or (…)` in a postcondition) is how you say which
outcome you meant.

An item that **was** asked and left unanswered is a separate, runtime case: see
`qml-preconditions`.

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
Screen-Out Routing pattern in §7.3). Reserve postconditions for **consistency**: relations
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

### 6. Code Blocks and Variables

#### 6.1 Variable Scope
**IMPORTANT**: All variables in QML are **global**. There is no variable scoping - any variable created or modified in any code block (including codeInit) is accessible and modifiable from any subsequent code block in the questionnaire.

**A variable holds a value only after a codeBlock that assigns it has actually run on the respondent's path.** Variable state follows the items that ran: if the assigning item was skipped by its precondition, sits later in the flow, or assigns on one `if` branch only, a later read raises `NameError`: in a precondition the reading item is skipped as degraded; in a postcondition the answer is accepted unchecked, and in a codeBlock the block stops part-way — both mark the survey critical and exclude it from datasets. When a respondent goes back and changes an answer, variables the new answer no longer produces are gone — not left over. The validator reports such a read as `uninitialized_read` (warning), naming the reader and the variable. Fix it by assigning a default in `codeInit` (`risk = 0`), assigning on both branches, or gating the reader on the same condition as the assignment (`q_b.outcome > 5 and risk == 1`).

```yaml
questionnaire:
  codeInit: |
    # These variables are global throughout the questionnaire
    total_score = 0
    risk_level = 0

  blocks:
    - id: b_first
      items:
        - id: q_first
          # kind, title, input ...
          codeBlock: |
            # Can access and modify global variables
            total_score += 10
            new_var = 5  # This becomes globally accessible

    - id: b_second
      items:
        - id: q_second
          # kind, title, input ...
          precondition:
            # Can reference any global variable in conditions
            - predicate: new_var > 3 and total_score >= 10
```

#### 6.2 Questionnaire Initialization (codeInit)
The `codeInit` section runs once, before any block or item is processed. Use it to give
every routing or accumulator variable its starting value.

```yaml
questionnaire:
  codeInit: |
    # Initialize routing/accumulator variables only. Do NOT pre-set an item's
    # outcome here — an outcome is produced by the respondent's answer (or a
    # later codeBlock that derives it), never seeded before the item runs.
    total_score = 0
    category = 1
```

#### 6.3 Item-Level Code Blocks
Execute Python code after item responses:
```yaml
- id: q_satisfaction_score
  kind: Question
  title: "Rate your overall satisfaction"
  codeBlock: |
    # All variables are global. Codes, not text: 3 = highly satisfied,
    # 2 = satisfied, 1 = unsatisfied (a text value is not verified)
    if q_satisfaction_score.outcome >= 8:
        satisfaction_category = 3
        bonus_points = 10
    elif q_satisfaction_score.outcome >= 5:
        satisfaction_category = 2
        bonus_points = 5
    else:
        satisfaction_category = 1
        bonus_points = 0
    
    # Modifying global variable
    total_score += q_satisfaction_score.outcome + bonus_points
  input:
    control: Slider
    min: 0
    max: 10
```

#### 6.4 Supported Python Features (Z3-Verifiable Subset)

Code blocks are statically analyzed by the Z3 SMT solver. **Only use features listed here.** Anything else is either refused (an `unsafe_code` error) or runs at runtime while the validator takes the value it computes for no number, so every gate reading that variable is left out of verification: such a condition carries an `inexact_condition` (or, for dictionaries, string methods and `:=`, a `skipped_condition`) warning, and D4 counts it. An `if` test that orders or computes with an answer that may be unanswered (`<`, `>=`, `+`) is followed exactly in a simple codeBlock, one whose every statement reads only its own item's answer (directly or through a variable holding a copy of it, `k = q.outcome` in `q`'s codeBlock) and number variables set by plain assignments, and only assigns variables (no `.outcome` store, no other item's answer, no call): where the answer is missing the code stops at the test, as at run time, and neither branch runs. Any other `if` test that may meet a missing answer, and one built from an unverified construct, lets either branch run, so a check is proven only if it holds on every branch; a test built from an unverified construct also leaves what the branches set unverified. A statement outside this subset also leaves unverified the answer of every item it touches other than by reading one whole number of it, and it may stop the code as an error does, so the validator does not assume the statements after it ran: keep what must stay verified before it, or in another item's codeBlock (only a literal assigned to a variable is known not to stop it). A statement of this subset that reads a value the validator does not verify is treated the same way: what it sets is unverified and the statements after it are not assumed to have run. The main verified and runs-but-unverified forms are held by one test, `askalot_qml` `tests/integration/test_unverified_constructs.py` (`VERIFIED` / `UNVERIFIED`), which the public QML syntax page cites too.

**Data Types:**
- **Integers**: every number is a whole number
- **Booleans**: write `0`/`1`. `True`/`False` run but are not verified, in a condition or as a value a code block stores.
- **Strings run but are never verified.** A codeBlock that writes text (`track = "detailed"`) leaves the variable unverified, so every condition reading it is left out of verification and carries an `inexact_condition` warning (the same holds for `None` and for a copy of the answer to a question that may not be asked), and a condition that compares text (`track == "detailed"`, `q_text.outcome == "yes"`) is a `skipped_condition`. Code a routing key as a whole number (`track = 1`, with a comment naming what 1 means).
- **Lists/Tuples/Sets**: only as **literals** in `in`/`not in` tests and inside `sum([...])`

**Operators:**
- **Arithmetic**: `+`, `-`, `*`, and `//` (floor division) or `%` (modulo) **by a positive integer literal** (`x // 2`, `x % 3`; by a variable they run but are not verified). Whole numbers only: `/`, a decimal literal, `float()`, a negative power and fractional functions (`math.sqrt`, `statistics.mean`, `random.random`) make the QML refuse to load. Scale instead (`100 * part // 4`).
- **Bit test**: `x & <literal>` (the Checkbox idiom, §4.3), verified in a precondition or postcondition; in a code block it runs but the variable it computes is not verified
- **Comparison**: `<`, `<=`, `>`, `>=`, `==`, `!=` (chained comparisons like `a < b < c` also work)
- **Boolean**: `and`, `or`, `not`
- **Membership**: `in`, `not in` a literal list or tuple of whole numbers
- **Unary**: `-` (negation)
- In a code block a comparison, a membership test and `and` / `or` / `not` are verified as a test (of an `if`, of a ternary, inside `int()`). Stored as a value (`flag = x > 3`) they are not: write `flag = int(x > 3)`.

**Control Flow:**
- **Conditionals**: `if`, `elif`, `else` (nested to arbitrary depth), and the ternary `a if c else b`
- **Loops are not verified.** A `for` or `while` loop runs, but the validator does not follow it: every variable assigned inside is unconstrained afterwards. Write an accumulation out (`a + b + c`) or as `sum([a, b, c])`.

**Variable Operations:**
- **Assignment**: `variable = value`
- **Multi-target assignment**: `a = b = value` (tuple unpacking `a, b = 1, 2` runs but is not verified)
- **Augmented Assignment** of a variable: `+=`, `-=`, `*=`, and `//=`, `%=` by a positive integer literal
- **Item Outcome Access**: `item_id.outcome` (read), one whole number at a time: a single answer, one matrix cell (`m.outcome[0][1]`), a Range end (`.low` / `.high`). One answer of a QuestionGroup (`g.outcome[1]`), a row or a whole list (`row = m.outcome[0]`) and a Textarea's answer run but are not verified in a code block.
- **Item Outcome Assignment**: `item_id.outcome = value` (write) for a single-answer question, one matrix cell `m.outcome[0][1] = value`. A codeBlock that answers an item the walk has not reached yet means that item is never asked. Any other store runs but leaves that answer unverified: an update (`q.outcome += 1`), `None`, text or a list stored into an answer, a store into a Range answer (`r.outcome = [1, 5]`) or into one answer of a QuestionGroup, a store through a variable (`a.outcome = 1`), a method (`q.from_outcome(1)`).

**Built-in Functions:**
- **`sum([...])`** over a literal list or a comprehension with literal `range` bounds, **`abs(x)`**, and **`int(<comparison>)`** (`int(q.outcome > 3)` is 0 or 1) are verified, each with one positional argument (`sum(xs, start=0)` and `int(x)` of a number are not), the comprehension as a list (`sum([x for i in range(3)])`; the generator form `sum(x for i in range(3))` is not, and at runtime it cannot read a variable), and only while no code assigns to the built-in's name (`abs = 0` leaves every `abs(...)` unverified).
- `len`, `min`, `max`, `round`, `sorted`, `bool()` and `**` run but are not verified when they compute a code-block variable. Use explicit arithmetic and `if`/`else` instead (`bool(x)` is `int(x != 0)`). A comprehension is verified only inside `sum([...])` with literal `range` bounds; `sum([x for x in [a, b]])` is not.
- `math`, `random`, `statistics`, `itertools`, `functools`, `collections` and `re` are available without `import` (whole-number members only); nothing they compute is verified.

**Preconditions and postconditions have a narrower verified grammar.** A condition is verified only when built from answer reads (`q.outcome`, a QuestionGroup or matrix cell by literal indices, a Range end `.low` / `.high`), variables, whole-number literals, comparisons (chained too), `in` / `not in` a literal list or tuple of whole numbers, `and` / `or` / `not`, `+` / `-` / `*`, `//` and `%` by a positive literal, `&` by a literal mask or between two Checkbox answers, a None test on an answer placed before, and guarding, the condition's other reads (§5.1), and the folds `sum([...])`, `all([...])`, `any([...])` and `len(set([...])) == N` over listed values or a list comprehension on `range()` (below). A Textarea answer appears only in a None test, a truth test or a comparison with a whole-number literal. Anything else runs during the interview but is left out of the proof and reported as a `skipped_condition` warning naming the construct: a text comparison, any other call (`len`, `min`, `max`, `abs`), a ternary, any other comprehension, `True`/`False`, a None test on a variable, an item read without `.outcome` (`q_age > 18`), and a comparison used as a number (`(a.outcome == 1) + (b.outcome == 1) <= 1`; `int(<comparison>)` is verified in a code block only). The same test file holds those lists (`PREDICATE_VERIFIED` / `PREDICATE_UNVERIFIED`).

#### 6.5 NOT Supported in Code Blocks

**Refused (`unsafe_code` error — the file validates as invalid):**
```python
import math                    # No imports
def calculate(): pass          # No function definitions (the call is refused)
f = lambda x: x*2              # No lambda functions (the call is refused)
class MyClass: pass            # No class definitions
```

**Runs, but never verified — do not use:**
```python
my_list.append(value)          # Method calls (.append/.upper/.index ...)
data = {}                      # Dictionaries
count = len(my_list)           # len / min / max / sorted
result = [x*2 for x in range(5)]   # A list kept in a variable
while condition: pass          # while loops
for i in range(5): total += i  # for loops, break/continue
try: ...                       # try/except (naming `Exception` is an undefined-name error)
except: ...
```

**Folds inside a precondition or postcondition are verified**, unlike in a code
block. They are written out cell by cell before the condition is judged:
```python
sum([m.outcome[0][k] for k in range(4)]) == 100                                  # a fixed sum
all([m.outcome[j][k] >= 1 for j in range(len(m.rows)) for k in range(4)])        # every cell
all([m.outcome[j][k] == m.outcome[k][j] for j in range(3) for k in range(3) if k > j])  # symmetry
len(set([r.outcome[i] for i in range(3)])) == 3                                  # distinct ranks
```
The limits (list form only, bounds known before the interview, 1,000 values) are in
`matrix-constraint-patterns.md`.
The whole answer or a whole row read as a value (`qg.outcome == 1`, `m.outcome[0]`) is
runtime-only too. A comparison that does arithmetic or an ordering on a cell raises when
the cell is unanswered; see `matrix-constraint-patterns.md` ("Unanswered cells") for what
happens then.

`print()` runs and its output is discarded.

**Allowed Examples:**
```python
# Simple arithmetic
total = q1.outcome + q2.outcome * 2

# Conditionals
if age >= 18:
    adult = 1
else:
    adult = 0

# A 0/1 flag from a comparison
eligible = int(age >= 18 and income > 50000)

# Membership tests
if q_choice.outcome in [1, 2, 3]:
    category = "low"
elif q_choice.outcome in [4, 5]:
    category = "high"

# Deriving a value from multiple outcomes (justified — not a pass-through copy)
age_difference = q_spouse_age.outcome - q_age.outcome

# Answering a later item from code: q_optional is then never asked on this path
if q_owns_car.outcome == 0:
    q_optional.outcome = 0
```

#### 6.6 Item Lifecycle and Code Block Execution Order

Each item is processed in this strict order:

1. **Precondition** — evaluated to determine if the item is shown. Can reference other items' outcomes and variables set by prior items' code blocks. Cannot reference the current item's outcome (it hasn't been collected yet).
2. **Collect outcome** — the respondent answers the question (outcome is assigned).
3. **Postcondition** — evaluated after the outcome is collected. Can reference any outcome or variable, though most commonly used to validate the current item's outcome. Variables still hold their **prior** values from earlier items, since the current item's code block has not executed yet.
4. **Code block** — executes after the postcondition passes. Can read the current item's outcome and update global variables for use by subsequent items.

The key consequence: a postcondition referencing a variable that the same item's code block also updates will see the value from **before** this item — the code block's update only takes effect for subsequent items.

Code blocks execute in this global sequence:
1. **codeInit**: Runs once at questionnaire start
2. **Item codeBlocks**: Run after each item's postcondition passes, in file order (items are asked in the order they are written)

```yaml
questionnaire:
  codeInit: |
    step = 1  # Global variable initialized

  blocks:
    - id: b_main
      items:
        - id: q1
          # kind, title, input ...
          codeBlock: |
            step = 2  # Modified globally
            result1 = q1.outcome * 10

        - id: q2
          # kind, title, input ...
          precondition:
            - predicate: step == 2  # Can check the modified value
          codeBlock: |
            step = 3
            result2 = result1 + q2.outcome  # Can access result1
```

#### 6.7 State Variable Discipline

Every `codeInit` variable narrows what the solver can prove, so the default is to
**reference `q_item.outcome` directly** and create a variable only when you genuinely
cannot. An outcome reference is inside the Z3-verified envelope — the solver knows its
domain from the input control and reasons about every gate on it. A variable is only as
verified as its wiring: if nothing produces it, or nothing reads it, the logic it was
meant to carry silently enforces nothing. **Every unnecessary variable removes logic from
formal verification.**

**A `codeInit` variable is justified by exactly one of four uses:**

1. **Accumulate** across items — a running counter or sum (`risk_score += 20`).
2. **Derive** a value from multiple outcomes (`actual_hours = q_end.outcome - q_break.outcome`).
3. **Classify** an outcome into a routing key, coded as a whole number (`if q_path.outcome == 1: track = 1`).
4. **Consolidate** mutually exclusive producers into one name (`age` set by either `q_age_dob` or `q_age_manual`, never both).

If a variable does none of these, delete it and reference the outcome directly.

**Producer-and-consumer obligation.** Every `codeInit` variable must have at least one
`codeBlock` that assigns it (a producer) AND at least one precondition, postcondition, or
codeBlock that reads it (a consumer). A variable missing either half is a defect, not a
placeholder:

- No producer → a **frozen variable**: it keeps its `codeInit` constant for the whole run,
  so every gate on it is permanently true or permanently false while looking conditional.
  The usual cause is a planned producer (often in a stubbed or omitted section) that was
  never written.
- No consumer → a **write-only variable**: state computed and thrown away.

**Bare-name ban.** Every identifier in every predicate must resolve to an item id
(`q_x.outcome`) or a variable some `codeBlock` produces — nothing else exists at runtime.
A name with no producer anywhere in the file is a **phantom variable**: the predicate
evaluation namespace is closed (no runtime context is injected), so reading it raises.
A precondition that raises skips its item for every respondent; a postcondition that
raises accepts every answer unchecked and marks the survey `critical`. The validator
reports the name as `undefined_name` (error). If the value comes from outside the
interview, declare an external item (§3.5).

**Pass-through aliases are not variables.** A variable whose only assignment copies one
outcome unchanged adds indirection for nothing and shrinks verification coverage:

```yaml
# WRONG — pass-through alias: the copy leaves the verified envelope
codeBlock: |
  smoking_status = q_smoking.outcome
precondition:
  - predicate: smoking_status == 1

# RIGHT — reference the outcome directly (its domain is verified)
precondition:
  - predicate: q_smoking.outcome == 1
```

**The validator enforces this discipline.** `undefined_name` and `frozen_variable` (a
`codeInit` variable a condition reads and no codeBlock assigns, whether the gate comes out
always true or always false) are **errors**: the file fails validation.
`write_only_variable` and `pass_through_alias` are **warnings**. Treat every such finding
as a fix-item, not noise.

### 7. Best Practices and Design Patterns

#### 7.1 Creating Questionnaires from Requirements and Regulations

When transforming compliance rules, regulations, or requirements documents into QML questionnaires, follow this simplified approach:

**Focus on Three Core Elements:**
1. **Range**: Define the valid numeric range for each answer
2. **Preconditions**: Specify when a question should be asked
3. **Postconditions**: Define validation rules that must be satisfied

**Key Principle**: You do NOT need to manually construct complex dependency graphs between items. The built-in Z3 validator automatically handles logical coherence and path validation. Your role is to:
- Translate requirements into questions with integer outcomes
- Set appropriate ranges for responses
- Add preconditions for conditional requirements
- Add postconditions for compliance validation

**Example: Transforming a Regulation into QML**

Given regulation: "Companies with more than 50 employees must have a safety officer. The safety officer must have at least 3 years of experience if the company operates in manufacturing."

```yaml
- id: q_employee_count
  kind: Question
  title: "How many employees does your company have?"
  input:
    control: Editbox
    min: 1
    max: 10000
    
- id: q_has_safety_officer
  kind: Question
  title: "Does your company have a designated safety officer?"
  precondition:
    - predicate: q_employee_count.outcome > 50
  input:
    control: Switch
    on: "Yes"
    off: "No"

# The regulation says a >50-employee company MUST have one. That is a finding to
# record, not an answer to refuse: a postcondition `== 1` here would stop every
# non-compliant company at this item and leave no row behind. Ask, then route.
- id: q_no_officer_notice
  kind: Comment
  title: "Companies with more than 50 employees are required to designate a safety officer. Your answers will be recorded as non-compliant on this point."
  precondition:
    - predicate: q_employee_count.outcome > 50 and q_has_safety_officer.outcome == 0
    
- id: q_industry_type
  kind: Question
  title: "What is your primary industry?"
  input:
    control: Radio
    labels:
      1: "Manufacturing"
      2: "Services"
      3: "Retail"
      4: "Technology"
      5: "Other"
      
- id: q_safety_officer_experience
  kind: Question
  title: "Years of experience of your safety officer:"
  precondition:
    - predicate: q_has_safety_officer.outcome == 1
  postcondition:
    - predicate: q_industry_type.outcome != 1 or q_safety_officer_experience.outcome >= 3
      hint: "Manufacturing companies require safety officers with 3+ years experience"
  input:
    control: Editbox
    min: 0
    max: 50
```

`q_safety_officer_experience` above is a genuine postcondition: it relates the officer's
experience to the industry, and a respondent can always satisfy it by correcting a
mistyped number. The safety-officer requirement is not — no correction exists for "we do
not have one" — so it is recorded through routing and counted at analysis.

The validator then checks reachability, postcondition feasibility and global
consistency, and reports a dependency cycle as an error (`dependency_cycle`); it does
not resolve one for you. A condition that reads an item written after it, or a variable
a later item sets (again), is an error too (`file_order_conflict`): move the reader after
what it reads, as `proposed_order` in the validation answer shows.

#### 7.2 Block Organization
```yaml
blocks:
  # Screening/Qualification Block
  - id: b_screening
    title: "Eligibility Check"
    items:
      # Questions to determine eligibility
      
  # Main Content Blocks
  - id: b_demographics
    title: "About You"
    items:
      # Core demographic questions
      
  - id: b_experience
    title: "Your Experience"
    items:
      # Main survey questions

  # Branch Block: one guard for the whole run of items
  - id: b_car_owners
    title: "Your Car"
    precondition:
      - predicate: q_has_car.outcome == 1
    items:
      # Questions only car owners answer
      
  # Closing Block
  - id: b_closing
    title: "Final Questions"
    items:
      # Wrap-up questions and comments
```

#### 7.3 Progressive Disclosure Pattern
Show questions progressively based on previous answers. The follow-ups share one guard,
so they form their own block carrying it:
```yaml
- id: b_car
  items:
    - id: q_has_car
      kind: Question
      title: "Do you own a car?"
      input:
        control: Switch
        on: "Yes"
        off: "No"

- id: b_car_details
  precondition:
    - predicate: q_has_car.outcome == 1
  items:
    - id: q_car_brand
      kind: Question
      title: "What is your car's brand?"
      input:
        control: Dropdown
        labels:
          1: "Toyota"
          2: "Honda"
          3: "Ford"

    - id: q_car_satisfaction
      kind: Question
      title: "How satisfied are you with your car?"
      input:
        control: Slider
        min: 0
        max: 10
```

#### 7.3b Screen-Out Routing Pattern
A screener decides who continues. Gate the substantive blocks on the screener with
block-level preconditions, and give the screened-out respondent a closing Comment so the
interview ends legibly. The screened-out answer is stored — which is what makes
eligibility rates, mis-scope counts and refusal rates measurable at all.

```yaml
- id: b_screening
  items:
    - id: q_age_ok
      kind: Question
      title: "Are you 18 or older?"
      input:
        control: Switch
        on: "Yes"
        off: "No"
    - id: q_screened_out
      kind: Comment
      title: "Thank you — this survey is for adults only, and your answers end here."
      precondition:
        - predicate: q_age_ok.outcome == 0

- id: b_main
  precondition:
    - predicate: q_age_ok.outcome == 1
  items:
    - id: q_first_substantive
      kind: Question
      title: "..."
      input:
        control: Radio
        labels:
          1: "..."
          2: "..."
```

Do not write `postcondition: q_age_ok.outcome == 1` on the screener: it refuses the *No*
instead of routing it, and the respondent cannot leave the item.

#### 7.4 Scoring Pattern
Accumulate a score in an integer variable and gate on the score itself. A second
variable that only re-labels the score (`risk_category = 3`) is worth creating
only when several gates read it (§6.7).
```yaml
questionnaire:
  codeInit: |
    risk_score = 0

  blocks:
    - id: b_risk_assessment
      items:
        - id: q_smoking
          kind: Question
          title: "Do you smoke?"
          codeBlock: |
            if q_smoking.outcome == 1:
                risk_score += 20
          input:
            control: Switch
            on: "Yes"
            off: "No"

        - id: q_exercise_frequency
          kind: Question
          title: "On how many days a week do you exercise?"
          codeBlock: |
            if q_exercise_frequency.outcome < 3:
                risk_score += 10
          input:
            control: Editbox
            min: 0
            max: 7

        - id: q_high_risk_notice
          kind: Comment
          title: "Your answers suggest an elevated risk. The next questions go into more detail."
          precondition:
            - predicate: risk_score >= 30
```

### 8. Common Pitfalls to Avoid

#### Prefer Block-Level Gates over Scattered Cross-Block Item Gates
A later block depending on an earlier answer is normal — every optional module in a
large instrument does it. What makes a file hard to maintain is many *item-level* gates
in one block each reaching back to different earlier blocks. Prefer one of two shapes:

```yaml
# GOOD: the dependency is one block-level gate, read in one place
blocks:
  - id: b_financial
    items:
      - id: q_income
  - id: b_loan
    precondition:
      - predicate: q_income.outcome > 50000
    items:
      - id: q_loan_amount
      - id: q_loan_term

# ALSO GOOD: an item that depends on a sibling stays in the sibling's block
blocks:
  - id: b_financial
    items:
      - id: q_income
      - id: q_loan_eligible
        precondition:
          - predicate: q_income.outcome > 50000
```

```yaml
# AVOID: item-level gates scattered across blocks, each reaching back differently
blocks:
  - id: b_financial
    items:
      - id: q_income
  - id: b_misc
    items:
      - id: q_loan_eligible
        precondition:
          - predicate: q_income.outcome > 50000
      - id: q_unrelated
      - id: q_other_gated
        precondition:
          - predicate: q_income.outcome > 20000
```

#### Missing Value Definitions
An Editbox, Slider or Range without `min`/`max`, or a Radio, Dropdown or Checkbox
without `labels`, does not load (§4). A declared `scale` does not replace the
labels (§4.10).

### 9. Advanced Techniques

#### 9.1 Answers and Variables in Displayed Text (`{{expression}}`)
A displayed text can show an earlier answer or a variable: write the expression between
double braces. Single braces are plain text, so `{N}` or `{name}` stay as written.

```yaml
- id: q_age
  kind: Question
  title: 'How old is {{q_name.outcome or "your child"}}?'
  input: {control: Editbox, min: 0, max: 20}
- id: q_why
  kind: Question
  title: 'Why do you use {{q_brand.outcome or "this brand"}}?'
  input: {control: Textarea}
- id: q_rate
  kind: Question
  title: "Rate it"
  input:
    control: Slider
    min: 0
    max: 10
    left: "Worst of {{q_brand.outcome or 'the brands'}}"
    right: "Best"
  postcondition:
    - predicate: q_rate.outcome >= 3
      hint: 'Below 3 is not a rating for {{q_brand.outcome or "it"}}'
```

- **Where it works:** an item's `title` (Comment items too), QuestionGroup `questions`,
  Matrix `rows` and `columns`, `left` / `right` labels and a postcondition `hint` (an
  item's or a block's). It does **not** work in block titles or option `labels`; write
  those as plain text.
- **Every answer read needs a fallback.** Write `or "<literal>"` after the read:
  `{{q_name.outcome or "your child"}}`, `{{(q_n.outcome or 0) * 10}}`. The fallback
  shows when the answer is missing or the item was skipped. A read without one is
  refused when the questionnaire loads. The one exception is a bare
  `{{q_member_name.outcome}}` inside the Roster whose `subjectFrom` is that item.
- **A coded answer shows its label.** `{{q_activity.outcome or "it"}}` on a Radio or
  Dropdown shows the chosen option's label, not its code; on a Checkbox it shows the
  ticked labels joined by ", ".
- **Variables and arithmetic** work like in a condition (`{{total * 2}}`). Whole
  QuestionGroup, Matrix or Range answers cannot be shown as a value; read one cell
  (`g.outcome[2]`, `m.outcome[1][3]`) or a Range's `.low` / `.high`.
- **Only earlier items.** Reading an item that is asked later is an asking-order
  conflict, like in a precondition.
- **Typed text is safe.** What a respondent typed is shown as text, never read as an
  expression or markup.

To show a whole paragraph only to some respondents, use a Comment with a precondition:
```yaml
- id: q_high_income_msg
  kind: Comment
  title: "As a high-income earner, you may qualify for premium services"
  precondition:
    - predicate: income_category == 3  # 3 = high, a whole-number code
```

#### 9.2 Complex Branching Logic
```yaml
- id: q_initial_path
  kind: Question
  title: "Choose your survey path"
  codeBlock: |
    if q_initial_path.outcome == 1:
        survey_path = 1  # detailed
    else:
        survey_path = 2  # quick
  input:
    control: Radio
    labels:
      1: "Detailed Survey (20 questions)"
      2: "Quick Survey (5 questions)"

# Show different questions based on path
- id: q_detailed_1
  kind: Question
  precondition:
    - predicate: survey_path == 1
  # ...
```

#### 9.3 Aggregating QuestionGroup Responses
Z3 holds one variable per **QuestionGroup** answer, so a precondition or
postcondition that reads `qg.outcome[i]` with a literal `i`
(`qg.outcome[0] + qg.outcome[1] + qg.outcome[2] >= 9`) is verified. The
proof accounts for the two ways an answer is `None`: the whole group is `None`
until answered (gated out, or shown and left blank), so every `qg.outcome[i]`
read fails a precondition then; and an answered group leaves unanswered slots
`None`, so `qg.outcome[0] != 1` holds for an empty slot while
`qg.outcome[0] > 1` fails. Guard with `qg.outcome is not None and …` to test
the group first.

Not verified, reported as `skipped_condition`: the whole list read as a value
(`qg.outcome == 1`), a group inside a
Roster or capped Group, and any codeBlock write to a group. A codeBlock that
reads the answers runs at runtime, but the variable it computes is not proven
(an empty slot makes the sum raise and leaves it as it was):
```yaml
- id: q_service_ratings
  kind: QuestionGroup
  title: "Rate our services"
  questions:
    - "Speed"
    - "Quality"
    - "Support"
  codeBlock: |
    # Runtime-only: a codeBlock read of the answers is not modelled in Z3, so
    # the solver treats total_rating as unconstrained (not a proof).
    total_rating = q_service_ratings.outcome[0] + q_service_ratings.outcome[1] + q_service_ratings.outcome[2]

    # Categorize based on total (3 questions, scale 1-5, so range 3-15)
    if total_rating >= 12:
        service_satisfaction = 3  # excellent
    elif total_rating >= 9:
        service_satisfaction = 2  # good
    else:
        service_satisfaction = 1  # needs improvement
  scale:
    polarity: unipolar
    points: 5
  input:
    control: Radio
    labels:
      1: "Poor"
      2: "Fair"
      3: "Good"
      4: "Very good"
      5: "Excellent"
```

**QuestionGroup vs Matrix.** A **`MatrixQuestion`** models each cell
(`m.outcome[j][k]`) too. To verify an aggregate, write it in the condition
itself (`sum([m.outcome[0][k] for k in range(4)]) == 100`), not in a codeBlock (see
`matrix-constraint-patterns.md`).

### 10. Testing and Validation Guidelines

When creating QML questionnaires, ensure:

1. **All paths are reachable**: Test that every question can be reached through at least one valid response path
2. **Postconditions are satisfiable**: Verify that validation rules don't create impossible situations
3. **Variables are initialized**: Ensure all variables used in conditions are defined in codeInit or prior code blocks
4. **Value definitions are correct**: Check that min/max make sense for range controls, and label keys are valid integers for selection controls
5. **Variable producers before consumers**: Items that set a variable (via response or codeBlock) must appear before items whose preconditions or postconditions reference that variable. Blocks are displayed in their defined order, but items within a block are ordered by dependency topology — items at the same dependency level have no guaranteed order, so a conditional item never inherits a sibling item's precondition: it is gated by its own complete condition, from the block guard it sits under, its own precondition, or both
6. **Labels are complete**: All referenced label keys must be defined in the labels map

### Example: Complete Demographic Questionnaire

```yaml
qmlVersion: "2.0"
questionnaire:
  title: "Customer Demographics and Preferences"
  codeInit: |
    # Classification key: produced in b_employment (q_income) and read by the
    # closing premium-offer message. Every codeInit variable must be both
    # produced by a codeBlock and read by a consumer (see §6.7).
    customer_segment = 1  # 1 = standard, 2 = standard plus, 3 = premium
    
  blocks:
    - id: b_basic_info
      title: "Basic Information"
      items:
        - id: q_welcome
          kind: Comment
          title: "Welcome! This survey will take approximately 5 minutes."
          
        - id: q_age
          kind: Question
          title: "What is your age?"
          input:
            control: Editbox
            min: 18
            max: 120
            left: "I am"
            right: "years old"
            
        - id: q_gender
          kind: Question
          title: "What is your gender?"
          input:
            control: Radio
            labels:
              1: "Male"
              2: "Female"
              3: "Non-binary"
              4: "Prefer not to say"
              
    - id: b_household
      title: "Household Information"
      items:
        - id: q_marital_status
          kind: Question
          title: "What is your marital status?"
          input:
            control: Radio
            labels:
              1: "Single"
              2: "Married/Partnership"
              3: "Divorced"
              4: "Widowed"
              
        - id: q_household_size
          kind: Question
          title: "Including yourself, how many people live in your household?"
          input:
            control: Editbox
            min: 1
            max: 15
            
        - id: q_children
          kind: Question
          title: "How many children under 18 live in your household?"
          precondition:
            - predicate: q_household_size.outcome > 1
          postcondition:
            - predicate: q_children.outcome < q_household_size.outcome
              hint: "Number of children must be less than household size"
          input:
            control: Editbox
            min: 0
            max: 10
            
    - id: b_employment
      title: "Employment and Income"
      items:
        - id: q_employment_status
          kind: Question
          title: "What is your employment status?"
          input:
            control: Dropdown
            labels:
              1: "Employed full-time"
              2: "Employed part-time"
              3: "Self-employed"
              4: "Unemployed"
              5: "Retired"
              6: "Student"
              
        - id: q_income
          kind: Question
          title: "What is your annual household income?"
          codeBlock: |
            # Classify the income bracket into a routing key (justification: classify).
            # q_income.outcome is the label key (1-6), not a dollar amount.
            if q_income.outcome >= 5:
                customer_segment = 3
            elif q_income.outcome >= 3:
                customer_segment = 2
          input:
            control: Dropdown
            labels:
              1: "Under $25,000"
              2: "$25,000 - $49,999"
              3: "$50,000 - $74,999"
              4: "$75,000 - $99,999"
              5: "$100,000 - $149,999"
              6: "$150,000 or more"

        - id: q_premium_offer
          kind: Comment
          title: "As a premium customer, you qualify for our exclusive offers."
          precondition:
            # Consumer: customer_segment is produced in q_income and read here.
            - predicate: customer_segment == 3

        - id: q_thank_you
          kind: Comment
          title: "Thank you for completing the survey!"
```

## Summary

When creating QML questionnaires, think declaratively:
1. **Declare constraints, not flow** - Preconditions and postconditions define the logic; the Z3 solver verifies consistency
2. **Always define valid values** - `min`/`max` for range-based controls, `labels` for selection controls, plus a declared `scale` on a rating question (§4.10)
3. **Use preconditions** - Define when a question applies, not how to navigate to it
4. **Use postconditions for consistency, routing for eligibility** - A postcondition relates answers; one that admits a single answer ends the interview and hides the answer you wanted to count
5. **Choose the right control** - Match the UI to the data type (see Section 4.9)
6. **Keep code blocks Z3-verifiable** - Only use the supported Python subset of §6.4 (no loops, `len`, `min`/`max` or method calls)
7. **Gate sections at the block** - A later block that depends on an earlier answer carries one block-level precondition; item-level gates stay beside the item they depend on
8. **Provide helpful hints** - Make postcondition messages user-friendly
