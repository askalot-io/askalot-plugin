---
name: validity-reliability
description: Use when designing items for later psychometric validation, evaluating the reliability of a measurement scale (Cronbach's α, McDonald's ω, test-retest, inter-rater), demonstrating validity (content, criterion, construct), planning an instrument development workflow (item pool, pretest, factor analysis), or interpreting Cronbach's α caveats and thresholds. Distilled from Bohrnstedt's and Alwin's measurement chapters in Marsden & Wright (2010), Saris & Gallhofer (2007) and Krosnick & Presser (2010).
---

# Validity & Reliability — Instrument Quality Reference

Practitioner-level guide for Designers (building items that *can* be
validated) and Analysts (evaluating whether a scale *is* valid and
reliable). If a question goes deeper, search the methodology library
(`search_methodology_library`; the `methodology-library` skill
describes the tools). The citation keys below are the library's paper
keys: `marsden2010handbook` (Bohrnstedt, ch. 11 "Measurement Models for
Survey Research", and Alwin, ch. 12 "How Good is Survey Measurement?"),
`bethlehem2012design` (Saris & Gallhofer 2007; the key keeps an older
stem), `krosnick2010questionnaire` (Krosnick & Presser) and
`deleeuw2008international` (Campanelli, ch. 10 "Testing Survey
Questions"). Page numbers are the library text's pages.

The files this skill names sit beside the SKILL.md of the skill that holds them; when one is not there, read it with the Askalot connector's `get_skill_reference` tool, passing `<skill>/<file>` (`survey-design/standard-scales.md`).

Some numbers here are common psychometric rules of thumb that no
library source states: they are marked **rule of thumb**. Give them as
conventions, never with a library citation.

What the platform computes itself is narrow: Cronbach's α per battery
(the sub-items of one QuestionGroup or MatrixQuestion, three or more)
and per construct the item inventory records on three or more items of
one declared scale, with out-of-scale answers left out, the items the
inventory marks reverse-worded reversed, and a second figure without
the respondents who straightlined; the Gold
scale score's α, computed after the analyst's chosen items are
reversed; plus straightlining, speeders and item nonresponse. CVR, factor analysis, McDonald's ω, test-retest and κ
are not computed; they need the exported data and the researcher's
own analysis. Recommend them, do not report them as available.

---

## 1. Validity — three kinds of evidence, each a separate claim

Validity is not one number a scale has. A measure has as many
validities as there are uses and criteria it is put to, and one looks
for *evidence* of validity rather than an estimate of it
(marsden2010handbook, p.~392, p.~428). Reliability is necessary but
not sufficient: a measure's correlation with any criterion cannot
exceed its reliability (marsden2010handbook, p.~428).

### Content validity — does the item set cover the construct?

Content validity is a sampling question: are the items a
representative sample of the construct's domain of meaning
(marsden2010handbook, p.~394)? The procedure:

1. Search the literature for how the concept is used and measured,
   then add facets from your own insight into the construct.
2. Stratify the domain into its major facets (and sub-facets).
3. Write several items per facet — "at least 7–10 items for each
   (sub)stratum" — because items rarely perform as expected and an
   item not written now is lost (marsden2010handbook, p.~394–395).

> "Items that perform poorly can later be excluded, but an item not
> considered at this stage is lost forever."
> (marsden2010handbook, p.~395)

An expert panel rating each item essential / useful / not necessary,
scored with Lawshe's **Content Validity Ratio**
$\mathrm{CVR} = (n_e - N/2)/(N/2)$, is a common way to document the
review (**rule of thumb**: 5–30 experts; retain items with CVR
$\geq 0.62$ for $N = 10$, $\geq 0.42$ for $N = 20$, $\geq 0.33$ for
$N = 30$). Bohrnstedt's caution applies: content coverage has no
rigorous test of its own and is in the end shown through construct
validation (marsden2010handbook, p.~395).

### Criterion validity — does the scale align with a benchmark?

- **Concurrent**: correlates with a criterion measured at the same
  time; includes the known-group technique (groups that should differ
  do) (marsden2010handbook, p.~393).
- **Predictive**: predicts a future criterion
  (marsden2010handbook, p.~392–393).

Criteria in survey research are often poorly measured themselves, so
criterion correlations are attenuated; treat them as limited evidence
(marsden2010handbook, p.~393).

### Construct validity — does the scale measure the intended concept?

Two kinds of hypothesis must both hold: items of one facet correlate
because they share the construct, and the constructs correlate with
other constructs as theory says (marsden2010handbook, p.~395–396).
Since the dimensionality is rarely known in advance, Bohrnstedt's
procedure (marsden2010handbook, p.~396):

1. Exploratory factor analysis of the whole item pool.
2. Retain enough factors to explain the covariation (fit statistics,
   e.g. Tucker–Lewis).
3. With more than one factor, decide which are substantive and which
   are nuisance factors.
4. Remove items related to no factor or to more than one domain.
5. Re-fit the remaining items with confirmatory factor analysis.

**Rule of thumb** for step 4: loadings $\geq 0.40$ on the posited
factor (preferably $\geq 0.60$) and no cross-loading $> 0.40$.

Convergence across *maximally different* methods is the strongest
evidence (Campbell & Fiske's principle; marsden2010handbook, p.~429);
the multitrait–multimethod design separates trait (valid) from method
(invalid) variance (marsden2010handbook, p.~434–436;
bethlehem2012design).

---

## 2. Reliability — different designs answer different questions

**Reliability** is the share of observed variance that is true-score
variance. Every estimate needs repeated measures: replicates on one
occasion, or a re-interview (marsden2010handbook, p.~430–431).

| Method | What it measures | Typical statistic | Watch out for |
|---|---|---|---|
| Test-retest | Stability over time | Correlation of the two occasions | Short intervals inflate it through memory; long ones confound real change; correlated errors cannot be separated (marsden2010handbook, p.~378–379; bethlehem2012design, p.~203) |
| Parallel forms | Two equivalent forms | Correlation of the forms | Truly parallel forms are hard to build (marsden2010handbook, p.~376, p.~379) |
| Split-half | Two halves of one scale | Spearman–Brown corrected r | Different splits give different answers; superseded by α (marsden2010handbook, p.~380) |
| Internal consistency | Items of one composite cohere | Cronbach's α, McDonald's ω | Assumptions below (marsden2010handbook, p.~381, p.~432–433) |
| Inter-rater | Agreement between coders | Cohen's κ, Krippendorff's α | Coded open ends, observations (`krippendorff2011_alpha`) |

### Cronbach's α — the most cited, most abused

α is a lower bound to the reliability of an unweighted sum of items,
and equals it only when the items are tau-equivalent; it equals the
mean of all split-half correlations (marsden2010handbook, p.~381).

**Thresholds** (**rule of thumb**; no library source sets them):

- $\alpha \leq 0$ — serious flaw; check reverse-coding
- $0 < \alpha < 0.5$ — discard or heavily revise
- $0.5 \leq \alpha < 0.7$ — moderate; revise items. From 0.6 it is
  acceptable for an exploratory or pilot study
- $0.7 \leq \alpha < 0.9$ — good; 0.7 is the minimum for confirmatory
  use
- $\alpha \geq 0.9$ — may indicate redundancy; inspect inter-item
  correlations and consider removing duplicates

> "One can achieve a reliability of 0.8 for $x_n$ with two items of
> reliability 0.7, four of reliability 0.5 or ten of reliability 0.3."
> (marsden2010handbook, p.~377)

### Cohen's κ thresholds (inter-rater)

**Rule of thumb**: $\kappa$ 0.41–0.60 moderate · 0.61–0.80
substantial · above 0.80 almost perfect.

---

## 3. Instrument development workflow

The lifecycle for a new scale:

1. **Concept and facets.** Literature search; stratify the construct's
   domain into facets (marsden2010handbook, p.~394).
2. **Item pool.** Several items per facet, more than you will keep
   (marsden2010handbook, p.~394–395); simple, familiar words, one
   thing per item, no single or double negations
   (krosnick2010questionnaire, p.~2).
3. **Expert review.** A panel checks coverage and wording (CVR, §1);
   expert review is one of the pretest methods without data collection
   (krosnick2010questionnaire, p.~32–33).
4. **Question testing.** Cognitive interviews and a small field test,
   problems fixed and the revised questions tested again: "the final
   survey should not contain any untested questions"
   (deleeuw2008international, p.~186–187; krosnick2010questionnaire,
   p.~32–37).
5. **Psychometric pretest.** A sample like the target population, large
   enough for maximum-likelihood factor analysis
   (marsden2010handbook, p.~395).
6. **Statistical evaluation.** Factor analysis per §1, then the
   reliability of each confirmed composite (α, or ω / a congeneric
   model when loadings differ) (marsden2010handbook, p.~396–398).
7. **Refinement.** If many items were dropped or rewritten, test again;
   Bohrnstedt's own example ends with "additional developmental work
   (i.e., evaluating additional items using new samples)"
   (marsden2010handbook, p.~399).

**Sample sizes** (**rule of thumb**): 5–10 cognitive interviews with
members of the target population; a field pilot of 30–50 for
wording and variance; for factor analysis 5 respondents per item at
minimum, 10 per item preferred, and the Comrey tier 100 poor · 200 fair
· 300 good · 500 very good · 1000+ excellent.

---

## 4. Validity threats in web surveys — and mitigations

**Mode effects and social desirability.** Self-administered is
generally better than interviewer-administered for sensitive topics,
but phrasing still matters (`survey-design`).

**Agree/disagree batteries and acquiescence.** Respondents agree with
assertions more than they disagree with their opposites, and
item reversals fix this only when the reversed assertion is as extreme
as the original and avoids "not", whose negation makes items harder
and noisier (krosnick2010questionnaire, p.~14–15). Construct-specific
rating scales that display the evaluative dimension are more reliable
and valid than agree/disagree, true/false or yes/no items
(krosnick2010questionnaire, p.~16; bethlehem2012design, p.~162).
Prefer them over agree/disagree; where a battery keeps agree/disagree
items, write only reversals that meet those two rules. Reverse keying is chosen in analysis
(the Gold scale score), not in QML.

**Careless responding / straightlining.**
- Embed **attention checks**: rephrase-and-repeat pairs, simple
  instructional manipulation checks ("choose option 3 for this item"
  — sparingly, not overused).
- Flag straightliners via response variance on matrix questions
  (the platform reports a straightlining score per battery and per run
  of standalone items declaring the same scale with the same labels; the `data-quality`
  skill describes it).

**Item-level threats** (krosnick2010questionnaire, p.~2).
- **Avoid double-barreled**: "Have you experienced nausea *and*
  vomiting?" → split into two.
- **Avoid single or double negations** ("do not" scales test reading
  comprehension, not attitude).
- **Precise quantifiers**: "in the last 24 hours" > "usually";
  "at least 3 times per week" > "often".
- **Scale length and labels.** Reliability is lower with only two or
  three points; 7 points are probably optimal for many bipolar
  judgements, and labelling every point with words that divide the
  continuum into equal steps raises reliability
  (krosnick2010questionnaire, p.~10, p.~12–13). The standard sets the
  platform uses are in `survey-design`, `standard-scales.md`.

**Questionnaire length.** Fatigue cascades into straightlining and
dropout. Trim aggressively during pilot.

---

## 5. Cronbach's α caveats — what the number does NOT tell you

Four places where α misleads:

1. **Population-dependence.** Reliability depends on the population
   measured, not only on the instrument (marsden2010handbook,
   p.~430). Report α with the sample it was estimated on, never as a
   scale-level property.

   > "the level of reliability is influenced not only by the
   > properties of the measuring device and the conditions of
   > measurement, but also by the characteristics of the population in
   > which the measures are applied"
   > (marsden2010handbook, p.~430)

2. **Unidimensionality and independent errors.** α assumes every item
   measures one thing and that the items' errors are independent.
   Shared method variance (one battery, one format, memory of earlier
   answers) inflates it, so α "cannot be unambiguously interpreted as
   [a measure] of data quality" (marsden2010handbook, p.~433).
   **Verify the factor structure before interpreting α**, and prefer
   a congeneric model or McDonald's ω when loadings differ.
3. **Item-count inflation.** Composite reliability rises with the number
   of items for a given item reliability (Spearman–Brown;
   marsden2010handbook, p.~376–377). α = 0.92 on a 40-item scale is not
   obviously better than α = 0.80 on a 10-item scale.
4. **Unweighted sums and formative indicators.** α describes an
   unweighted sum score; a weighted sum can be considerably better, and
   α is not the right index for weighted sums or for a concept its
   indicators define (formative, e.g. socio-economic status)
   (bethlehem2012design, p.~298, p.~303).

And reliability is not validity: a consistent measure of the wrong
thing is still wrong (marsden2010handbook, p.~428).

---

## 6. QML design patterns that support later validation

Check for these when reviewing a questionnaire, and build them in when
writing one. They decide whether the collected data can support a
reliability or validity claim:

1. **Construct-specific scales over agree/disagree.** For a
   multi-item construct, ask on a scale that names the dimension
   (krosnick2010questionnaire, p.~16). Where an agree/disagree battery
   stays, balance it with reversed items written as §4 says. Code every
   item the same way (the lowest code = the negative or low end) and
   declare the scale; reverse keying is not a QML attribute. The analyst
   ticks the reverse-worded items when building the Gold scale score,
   which reverses them (2 × start + points − 1 − code) and reports α on
   that matrix. The α on the quality page reverses only the items the
   item inventory marks reverse-worded, and an unmarked one lowers it:
   mark every reversed item in the inventory, which also sets it to
   reverse in the proposed Gold scale score.
2. **One battery per construct.** Put a construct's items in one
   QuestionGroup or MatrixQuestion with three or more sub-items: that
   is the unit the platform computes α and straightlining over. A
   battery whose rows record different constructs gets no α of its own,
   only one per construct with three or more items. Declare
   its scale (`qml-syntax` §4.10).
3. **Attention checks.** 1–2 embedded checks per ~30 items, and no
   more than 2–3 in the whole survey (`survey-design`,
   `response-quality.md`).
4. **Parallel forms** for sensitive or stable constructs. Two
   equivalent batteries on one declared scale, balanced across
   respondents — enables alternate-form reliability, as far as the two
   forms really are parallel (marsden2010handbook, p.~379).
5. **A declared scale with the construct's own standard labels**
   (`survey-design`, `standard-scales.md`): 5 or 7 points when bipolar,
   4 or 5 when unipolar; a bipolar scale has a midpoint exactly when
   the count is odd. Don't collapse scales in
   code — the Analyst wants the raw ordinal data.
6. **Short open-ended follow-up** for headline constructs (optional
   one-sentence "anything else we missed?"). Lets the Analyst check
   discriminant validity qualitatively when closed-ended scales seem
   contradictory.
7. **Testing waves in the fielding plan.** Question testing before a
   psychometric pretest (§3). Don't skip — test data catches the items
   the expert review missed.

---

## 7. Cheatsheet — customer asks, you answer

| Customer asks… | Answer this way |
|---|---|
| "Is α = 0.68 good enough?" | By the usual rule of thumb, for an exploratory / new-construct scale, yes; for confirmatory use, revise items. Check the factor structure first: α assumes one dimension and independent errors (marsden2010handbook, p.~433). |
| "Why α = 0.93 on this scale is 'too high'?" | Likely item redundancy or shared method variance; inspect inter-item correlations, drop duplicates (marsden2010handbook, p.~433). |
| "Can we skip the pilot?" | No — testing is where item-level problems show up, and revised questions need testing again (deleeuw2008international, p.~187; krosnick2010questionnaire, p.~32). |
| "Why do we need reverse-worded items?" | Usually you don't: a construct-specific scale avoids acquiescence better than balancing agree/disagree items, and reversals help only when as extreme as the originals and free of "not" (krosnick2010questionnaire, p.~15–16). Tick any reversed item in the Gold scale score. |
| "How many experts for content validity?" | By convention 5–30, typically ~10, scored with Lawshe's CVR. More important is that the items sample every facet of the construct, several items per facet (marsden2010handbook, p.~394). |
| "Is a single Cronbach's α enough to call the scale 'validated'?" | No. α is reliability, not validity. You also need evidence on content coverage, construct validity (factor structure and expected relations to other constructs) and, where a criterion exists, criterion validity (marsden2010handbook, p.~392–396). |
