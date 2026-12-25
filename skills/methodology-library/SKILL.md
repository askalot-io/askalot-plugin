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
   as a cited quotation, up to 20 per call (a passage is about 200
   words). Passages beyond those are named, with the `after_chunk` that continues the read and the
   subsections that cover them; call again with that `after_chunk`, or
   read a subsection.
   With `section_query="…topic…"` instead of a section id, it returns
   the passages of the paper that best match the topic.
4. `search_methodology_library(query, top_k=10)` — full
   corpus search, for when you don't know which source or section holds
   the answer, or to check that no other source contradicts the one you
   read. Use a 2–10 word conceptual phrase, not a single keyword
   ("acquiescence bias mitigation" > "bias"). A search costs no
   model call, so ask one question per search rather than one broad
   phrase. Each hit names the section it lies in.

**What the library serves: passages with their citation.** Every
passage a tool returns is followed by a citation line: authors, year,
title, page, and the `paper_id`. Each passage stands on its own, so its
citation is always its own paper. An outside AI client connected to
Askalot receives each passage as a quotation of at most 150 words,
ending on a sentence. Askalot's own agents receive whole passages, as
many as fit one answer; the rest are named with the call that reads
them. A section read gives an outside client one passage in four.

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
- `bethlehem2004tadeq` — Bethlehem & Hundepool (2004): Automatically documenting and analysing complex electronic (computer-assisted) questionnaires: routing structure, readable documentation, complexity statistics and version comparison.
- `bethlehem2012design` — Saris & Gallhofer (2007): Designing survey questions systematically and predicting, evaluating and correcting their measurement quality (reliability, validity, method effects), using MTMM evidence and SQP.
- `bradburn2004asking` — Bradburn, Sudman & Wansink (2004): Practical reference for writing and ordering survey questions on behaviour, attitudes, knowledge, evaluations, psychographics and demographics, then assembling and testing questionnaires.
- `deleeuw2008international` — de Leeuw, Hox & Dillman (eds.) (2008): General graduate-level reference on survey design and practice across the whole survey life cycle, organised around coverage, sampling, nonresponse and measurement error.
- `dillman2014internet` — Dillman, Smyth & Christian (2014): Designing and implementing sample surveys by web, phone, mail and mixed mode using the Tailored Design Method, with numbered practical guidelines.
- `edimbus2007_practices` — Luzi, Di Zio, Guarnera, Manzari, de Waal, Pannekoek, Hoogland, Tempelman et al. (ISTAT/CBS/SFSO/Eurostat) (2007): Reference for designing, testing, monitoring and documenting editing and imputation (E&I) processes in cross-sectional business surveys, with recommended practices from European statistical institutes.
- `elliott2012application` — Shao, Klein & Xu (2012): Regression imputation for nonmonotone, past-value-dependent nonresponse in longitudinal surveys, applied to the Survey of Industrial Research and Development (SIRD).
- `fagan1988census` — Fagan & Greenberg (1988): Graph-theoretic modelling of questionnaire skip patterns to check routing structure, classify blank items, and edit inconsistent responses.
- `feeney2019logical` — Feeney & Feeney (2019): Formal, computer-readable representation of questionnaire skip logic, with algorithms that enumerate questionnaire paths and determine which persons are eligible for each question.
- `heeringa2010applied` — Heeringa, West & Berglund (2010): Applied, intermediate-level reference for design-based analysis of complex sample survey data, from design features and variance estimation through regression, survival analysis and imputation.
- `krippendorff2011_alpha` — Krippendorff (2011): Step-by-step computation of Krippendorff's alpha reliability coefficient across observer counts, levels of measurement and missing data.
- `krosnick1991response` — Krosnick (1991): Satisficing theory: why and when survey respondents shortcut cognitive effort on attitude questions, and which response biases result.
- `krosnick1993comparisons` — Krosnick & Berent (1993): Experimental evidence on how verbal labeling and branching of attitude questions affect reliability, and how format distorts party identification versus policy preference comparisons.
- `krosnick1997designing` — Krosnick & Fabrigar (1997): Evidence-based design of attitude rating scales: number of points, midpoints, verbal and numeric labels, and no-opinion filters, judged by reliability and validity.
- `krosnick1999_surveyresearch` — Krosnick (1999): Krosnick's 1999 review of survey methodology evidence on response rates, pretesting, interviewing style, questionnaire design, social desirability, and satisficing.
- `krosnick2010questionnaire` — Krosnick & Presser (2010): Evidence-based guidance on wording, response formats, question order and pretesting of survey questionnaires to reduce response error.
- `lenzner2010cognitive` — Lenzner, Kaczmirek & Lenzner (2010): Experimental evidence on which psycholinguistic question-wording features raise respondents' cognitive burden, measured through response times in a web survey.
- `likert1932_attitudes` — Likert (1932): Primary source for Likert's attitude-scaling technique: simple 1-to-5 summated scoring, statement selection, scale construction, and early reliability and validity evidence.
- `manski2008skip` — Manski & Molinari (2008): Formal decision analysis of skip sequencing: whether to ask an item of everyone, only a filtered subgroup, or not at all, under nonresponse and response error.
- `marsden2010handbook` — Marsden & Wright (eds.) (2010): Broad graduate-level handbook on the whole survey process: total survey error, sampling, questionnaire design and measurement, data collection modes, data preparation, and special designs.
- `olivos2024chatgptest` — Olivos & Liu (2024): Using GPT models as an extra questionnaire pretesting step before human testing, with two worked applications and cautions about their limits.
- `oppenheim1992questionnaire` — Oppenheim (1992): Classic general handbook on survey design, pilot work, interviewing, question wording, attitude scaling and projective techniques, with basic data processing and cleaning.
- `schiopu2015survey` — Schiopu-Kratina et al. (2015): Modelling questionnaires as directed acyclic graphs (survey charts) and transforming question order or merging questions to reduce expected question count and response burden.
- `schouten2009rindicator` — Schouten, Cobben & Bethlehem (2009): Defines R-indicators, which measure how representative survey response is from the variation in response propensities, as a complement to response rates.
- `schouten2013adaptive` — Schouten, Calinescu & Luiten (2013): Mathematical framework for adaptive survey designs that allocate data collection strategies to subgroups, optimizing response quality, mainly nonresponse error, under cost constraints.
- `schwarz1999_selfreports` — Schwarz (1999): How question wording, response formats, context and order shape self-reports of behaviors and attitudes, explained through cognitive and conversational processes.
- `stantcheva2023surveys` — Stantcheva (2022): End-to-end practical guide to designing online surveys and survey experiments that measure perceptions and attitudes and create identifying variation, especially in economics.
- `tourangeau2000psychology` — Tourangeau, Rips & Rasinski (2000): The cognitive psychology of how respondents answer survey questions: comprehension, retrieval, judgment and response, and the measurement errors arising at each stage.
- `xiao2020tell` — Xiao, Zhou, Liao, Mark, Chi, Chen & Yang (2020): Field-study evidence on AI chatbot versus web-form surveys for open-ended question response quality and participant engagement.
- `zhang2014speeding` — Zhang & Conrad (2014): Speeding in web surveys: how to flag it, which respondents speed persistently, and how it relates to straightlining in grid questions.
<!-- methodology-catalogue:end -->
