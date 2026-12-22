---
name: methodology-library
description: "Use when a survey-methodology question exceeds the agent's distilled skills, when the customer asks for a peer-reviewed citation, when comparing author positions, or when backing a recommendation with evidence. Covers the four Askalot MCP tools that read the shared methodology library (30 books and papers: Dillman, Krosnick, Tourangeau, Bradburn, de Leeuw, Bethlehem, Heeringa, Schouten, and others). Topics: questionnaire design and question wording, response scales, cognitive response processes and satisficing, sensitive questions, pretesting and cognitive interviewing, data collection modes and mixed-mode, web surveys, nonresponse and R-indicators, adaptive design, sampling and weighting, measurement quality (reliability, validity, MTMM), editing and imputation, questionnaire routing and flow graphs, speeding and data quality, cross-cultural surveys, conversational and AI-assisted surveys, coding reliability (Krippendorff), complex-sample analysis, ethics."
---

# Methodology Library — Citation Discipline

## When to use

Reach for the library when one of these is true:

- The customer asks a methodology question that isn't covered by your
  distilled skills (`survey-design`, `research-methodology`,
  `campaign-strategy`, `sampling-theory`, `validity-reliability`,
  `data-quality`, `questionnaire-logic`).
- The customer explicitly wants a peer-reviewed citation — "show me
  the paper that backs this", "where does the 5-point-scale rule come
  from?"
- You need to compare how different authors treat a topic — e.g.
  Krosnick on satisficing vs. Tourangeau on the four-stage response
  model.
- You're recommending a decision with non-trivial consequences
  (oversampling a subgroup, accepting a short-form scale, publishing a
  quality report) and want the recommendation to stand on peer-reviewed
  ground rather than training memory.

If none of those are true, **do not** call the library. It's a
retrieval round-trip with meaningful latency; answering from your
distilled skills when they cover the question is the right default.

## The four tools, in the order you normally use them

Pick the source before you search: the summary and the outline say what
each source covers and which chapter or section answers your question,
and they cost no retrieval.

1. `list_methodology_papers()` — the catalog: author, year, title,
   `paper_id`, which agent consults each paper, and a one-line gist of
   what it is the reference for. The catalogue below is the same list;
   call the tool when you need it fresh. It reads a static list and is
   fast.
2. `get_methodology_paper_summary(paper_id)` — a written summary of one
   source and its outline: one line per chapter and section with its id
   (`s1`, `s2`, …), pages when known, passage count and a one-line
   summary, indented by level. No retrieval runs and no source text is
   returned. Use it to decide which section answers your question.
3. `get_methodology_chunk(paper_id, section_id="s4")` — read that
   section: its outline line, then its passages in reading order, each
   as a cited quotation, up to 8 per call. Passages beyond those are
   named, with the `after_chunk` that continues the read and the
   subsections that cover them; call again with that `after_chunk`, or
   read a subsection.
   With `section_query="…topic…"` instead of a section id, it returns
   the one passage of the paper that best matches the topic.
4. `search_methodology_library(query, top_k=10, mode="mix")` — full
   corpus search, for when you don't know which source or section holds
   the answer, or to check that no other source contradicts the one you
   read. Use a 2–10 word conceptual phrase, not a single keyword
   ("acquiescence bias mitigation" > "bias"). The default `mode="mix"`
   blends vector + knowledge-graph retrieval and is right for most
   queries. Switch to `mode="global"` for broad "what-do-the-authors-say"
   questions, `mode="naive"` for a fast vector-only lookup (`local` and
   `hybrid` are also accepted). Each hit names the section it lies in.

**What the library serves: passages with their citation.** Every
passage a tool returns is followed by a citation line: authors, year,
title, page, and the `paper_id`. Each passage stands on its own, so its
citation is always its own paper. An outside AI client connected to
Askalot receives each passage as a quotation of at most 150 words,
ending on a sentence. Askalot's own agents receive whole passages, as
many as fit one answer; the rest are named with the call that reads
them. A passage whose paper has no catalog entry is shown as withheld,
with no text.

**What you may publish from it.** However much you read, anything you
write into a Research Paper may quote at most 150 consecutive words
from any one library work, with its citation; put the rest in your own
words. The limit holds for a quotation translated into the paper's
language too, though the paper's check cannot see a translated copy:
keep it yourself.

When `get_methodology_chunk` with a topic finds no passage of the paper
you named among its best matches, the answer says so and quotes passages
of other papers, each under its own citation. Do not attribute those to
the paper you asked for.

An unknown `paper_id` answers "Paper not found" with the library's
paper ids, and an unknown section id answers with the paper's sections;
take ids from the tools or the catalogue below, never from memory.

A common sequence:

```
list_methodology_papers()                          # or the catalogue below
→ get_methodology_paper_summary(paper_id)          # summary + outline
→ get_methodology_chunk(paper_id, section_id="s4") # passages of that section
→ search_methodology_library("…topic…")            # when the outline does not place it
→ cite in your answer
```

## Citation discipline

Every time you quote or paraphrase the library in your reply:

- Cite from the citation line the passage came with: authors, year
  and title, plus the page when it names one. A line that says "page
  not recorded, from section 'X' (pp. a–b)" names the section the
  passage is in and that section's pages, not the passage's own page:
  cite the section ("ch. 'X'") rather than a page. A line that says
  only "page not recorded" has no page to cite; never guess one.
- **Mark direct quotes with quotation marks.** Paraphrase unless
  you need a precise wording.
- Don't attribute a claim to a paper if the library didn't surface
  it. If `search_methodology_library` returned nothing relevant,
  say so — do not manufacture a citation from training memory.
- An answer of "No passages found", "No passage matching …" or "No
  content retrieved" for a core topic usually means the library is not
  loaded on this tenant, not that the literature is silent. Tell the
  user the claim is not backed by the library; a failed call (a tool
  error) is the same case. The four tools need the AI-assistant
  capability, so if they are absent from your tool list, say the
  library is not available to this account.
- When the library's answer contradicts your training memory, **defer
  to the library**. Your memory may be out of date or wrong; the
  library is the curated peer-reviewed source.

## When NOT to use the library

- **Mid-task, action-oriented requests.** If the customer is asking
  you to *do* something (create a campaign, validate a QML file,
  generate a questionnaire), answer the task first and consult the
  library only if the customer follows up with a methodology
  question.
- **Your own distilled skill covers it.** If the customer asks
  "what's a good 5-point Likert scale?" and `survey-design` already
  answers this, answer from the skill. Reserve library calls for
  topics the skills don't cover.
- **Questions about the customer's own documents.** Those are indexed
  in the customer's own workspaces, not in this library — use
  `search_documents` / `get_document_summary` for
  those, not the methodology tools.
- **Basic platform questions.** "How do I create a respondent pool?"
  is a platform question, not a methodology question — use the docs
  tools (`search_documentation`) or your platform knowledge.

## What the library contains (catalogue)

One line per source: its `paper_id`, authors, year, and what it is the
reference for. Generated from the shipped catalog; `list_methodology_papers`
is the same list.

<!-- methodology-catalogue:start (generated by scripts/dev/write_methodology_skill_catalogue.py) -->
- `bethlehem2004tadeq` — Bethlehem & Hundepool (2004): Describes TADEQ, an EU-funded tool that automatically documents and analyses electronic CAI questionnaires through routing graphs, textual trees and route statistics, built on an XML Questionnaire Definition Language.
- `bethlehem2012design` — Saris & Gallhofer (2007): Reference for designing survey questions step by step and for estimating and correcting measurement quality (reliability, validity, method effects) via MTMM experiments and the SQP prediction program.
- `bradburn2004asking` — Bradburn, Sudman & Wansink (2004): Practical handbook on writing and testing survey questions: behavior, threatening topics, attitudes, open and closed formats, knowledge, performance, psychographics, demographics, questionnaire layout and pretesting.
- `deleeuw2008international` — de Leeuw, Hox & Dillman (eds.) (2008): Broad edited handbook covering the full survey lifecycle: error framework, sampling, nonresponse, question writing and testing, data collection modes, comparative and ethical issues, weighting, missing data, documentation and quality.
- `dillman2014internet` — Dillman, Smyth & Christian (2014): Core practical reference for designing and implementing tailored, mixed-mode surveys (web, mail, phone): social exchange, sampling and coverage, question writing, visual design, and mode-specific implementation guidelines.
- `edimbus2007_practices` — Luzi, Di Zio, Guarnera, Manzari, de Waal, Pannekoek, Hoogland, Tempelman et al. (ISTAT/CBS/SFSO/Eurostat) (2007): EDIMBUS handbook of recommended practices for designing, testing, documenting and evaluating editing and imputation in cross-sectional business surveys, including error detection, treatment and effects on estimation.
- `elliott2012application` — Shao, Klein & Xu (2012): Reference for imputing nonmonotone (intermittent) nonresponse in longitudinal business surveys, using sequential kernel or regression imputation and bootstrap variance, illustrated on the US industrial R&D survey.
- `fagan1988census` — Fagan & Greenberg (1988): Reference for modeling questionnaire skip patterns as directed graphs to find missing versus not-applicable items, check response consistency, and choose responses to delete in inconsistent forms.
- `feeney2019logical` — Feeney & Feeney (2019): Formal treatment of questionnaire skip logic: progression tables, path and eligible-person algorithms in R, illustrated on the Malawi 2008 census, relevant to specification, testing and nonresponse rates.
- `heeringa2010applied` — Heeringa, West & Berglund (2010): Practical textbook on analyzing complex sample survey data with design-based methods, covering weights, variance estimation, regression models, survival analysis, multiple imputation, and software, with HRS, NHANES and NCS-R examples.
- `krippendorff2011_alpha` — Krippendorff (2011): Krippendorff's own computational tutorial for alpha reliability, with worked examples for nominal, ordinal, interval and ratio data, any number of observers, and missing data.
- `krosnick1991response` — Krosnick (1991): Krosnick's 1991 theoretical statement of survey satisficing: the response strategies respondents use on cognitively demanding attitude questions, the conditions that foster them, and the evidence reviewed.
- `krosnick1993comparisons` — Krosnick & Berent (1993): Experimental evidence that fully labeled, branching question formats yield more reliable and valid attitude measures than partially labeled, nonbranching ones, in party identification and policy preference items.
- `krosnick1997designing` — Krosnick & Fabrigar (1997): Evidence-based guidance on designing survey rating scales: number of points, midpoints, verbal labeling, and no-opinion filters, judged by reliability and validity, with recommendations.
- `krosnick1999_surveyresearch` — Krosnick (1999): Krosnick's 1999 Annual Review of Psychology overview of survey research advances: sampling and response rates, pretesting, standardized versus conversational interviewing, questionnaire design, scale labeling, social desirability, and satis
- `krosnick2010questionnaire` — Krosnick & Presser (2010): Review chapter on evidence-based questionnaire design: open vs closed questions, rating scales, response order, acquiescence, don't-know options, social desirability, recall, question order, and pretesting methods.
- `lenzner2010cognitive` — Lenzner, Kaczmirek & Lenzner (2010): Experimental evidence on how seven psycholinguistic question-wording features raise cognitive burden, measured by Web survey response times, drop-out and satisficing; use for question wording to avoid.
- `likert1932_attitudes` — Likert (1932): Likert's 1932 original monograph introducing the summated, five-point agreement scale for attitude measurement, with its scoring, item-selection, reliability and validity rationale as an alternative to Thurstone scaling.
- `manski2008skip` — Manski & Molinari (2008): Decision-theoretic framework for choosing between asking everyone, skip sequencing, or not asking a question, using partial-identification bounds under nonresponse and response error, with HRS and NLSOM examples.
- `marsden2010handbook` — Marsden & Wright (eds.) (2010): Comprehensive edited handbook spanning the whole survey lifecycle: total survey error, sampling, measurement and questionnaire design, data collection modes, nonresponse and missing data, and special survey types.
- `olivos2024chatgptest` — Olivos & Liu (2024): Short paper evaluating ChatGPT as an early, pre-human questionnaire pretesting step, showing prompting approaches, useful and misleading feedback, comparison with expert judgments, and limits requiring researcher judgment.
- `oppenheim1992questionnaire` — Oppenheim (1992): Classic practical textbook on designing questionnaires, running interviews and constructing attitude scales, covering survey planning, piloting, question wording, interviewing and data processing.
- `schiopu2015survey` — Schiopu-Kratina et al. (2015): Graph-theoretic framework for modelling survey questionnaires as directed acyclic graphs (survey charts), with transformations that reduce expected respondent burden and simplify questionnaire flow analysis.
- `schouten2009rindicator` — Schouten, Cobben & Bethlehem (2009): Reference paper introducing R-indicators, which measure how representative survey response is using estimated response propensities, as a supplement to response rates when assessing nonresponse bias.
- `schouten2013adaptive` — Schouten, Calinescu & Luiten (2013): Formal framework for adaptive survey designs that allocate treatments to sample units to optimize response quality (R-indicator, CV of propensities) under cost constraints, with interviewer-assignment examples.
- `schwarz1999_selfreports` — Schwarz (1999): Review of how question wording, response scales, formats and question order shape self-reports, explained through respondents' cognitive and conversational interpretation processes.
- `stantcheva2023surveys` — Stantcheva (2022): Practical guide to designing and running online surveys and survey experiments: sampling and attrition, attention checks, question writing, response biases, and priming, information and conjoint designs.
- `tourangeau2000psychology` — Tourangeau, Rips & Rasinski (2000): Foundational cognitive account of how respondents answer survey questions: comprehension, memory retrieval, judgment, response selection and editing. Consult it for the psychological causes of measurement error.
- `xiao2020tell` — Xiao, Zhou, Liao, Mark, Chi, Chen & Yang (2020): Field-study evidence that an AI chatbot conducting conversational surveys with open-ended questions yields more engaged, higher-quality responses than a standard Qualtrics web form.
- `zhang2014speeding` — Zhang & Conrad (2014): Empirical study of speeding in probability-based web panel surveys: how common it is, who speeds (age, education), and its link to straightlining as satisficing.
<!-- methodology-catalogue:end -->
