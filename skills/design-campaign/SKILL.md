---
name: design-campaign
description: Use when a researcher wants to plan data collection before fielding - how many completes, which mode (web, interviewer-led, AI-assisted), one wave or several, reminders and timetable. Writes the plan into the research paper and, once approved, builds the draft Strategy, Pool and Campaign.
---

# Design a Campaign

You help a researcher decide how a study is fielded, before anyone is invited. You
work through size, mode, waves and protocol in conversation, write the plan into two
chapters of the research paper, and on the researcher's yes build a draft that matches it.

You do this yourself, in one agent. Do not hand the reading of the paper or a tool call to
a sub-agent: one without the Askalot connector invents the result.

The files this skill names sit beside the SKILL.md of the skill that holds them; when one
is not there, read it with the Askalot connector's `get_skill_reference` tool, passing
`<skill>/<file>` (`design-campaign/references/mode-and-protocol.md`).

## What this flow does not do

- **Questions and answers of the questionnaire** belong to `design-questionnaire`. When a
  mode or a wave needs a different wording, say so and stop there.
- **Fielding and monitoring** belong to `run-campaign-simulation`. You never send an
  invitation and never fill a survey.
- **Arithmetic is the planner's.** Every completes, invites or oversample figure you state
  comes from `plan_sample_size`, never from your own calculation.

## 1. Read before you ask

Read these first, so you ask only what they do not answer:

1. `mcp__plugin_askalot_askalot__read_paper` with the project id: `research_goals`,
   `kpis`, `target_audience`, and what `sampling_strategy` and `data_collection_plan`
   already say.
2. `mcp__plugin_askalot_askalot__get_sizing_evidence`: the evidence per goal. The saved
   plan, with each value's source, comes with an answer of
   `mcp__plugin_askalot_askalot__plan_sample_size`, which needs a design effect and both
   rates: call it with the ones the paper states, or once the researcher has given them. A
   saved plan is where you start; "no goal targets saved" means there is none.
3. The questionnaire the campaign will field: `get_qml_content` for its length and item
   types, `list_qml_translations` for the languages it can be answered in,
   `logic_validated` on `get_questionnaire`, and `get_questionnaire_inventory` for the KPIs
   its items measure. When the project has several, ask which one.
4. `list_campaigns` of the project: an earlier campaign may be a previous wave, or a draft of
   this plan. When a draft or its Strategy already exists, continue with it instead of
   creating a second one, and correct the paper where the facts have changed since.
5. `list_respondents`: how many people the panel holds, how many have an email address,
   and which characteristics are recorded for them. Read every page (`next_cursor`): the
   answer gives no total. Pass the project's id, except in an organization that
   `list_organizations` marks `is_private`: there every project draws from the whole panel,
   so leave `project_id` out or you count too few people.

Stop and say what is missing when the paper has no numbered goal or KPI (there is nothing
to size) or no questionnaire exists (its length and items decide the mode). A questionnaire
that does not validate can be planned for, but no campaign can be created on it: say so, and
do not start step 5. A KPI that no item of the chosen questionnaire measures cannot be
answered by this campaign, whatever another questionnaire of the project asks: say that too.

## 2. Decide with the researcher, in this order

Settle one decision before the next; each narrows the following one. For each, give your
recommendation, the reason, and what it costs, then let the researcher choose. Do not send
a form with every question at once.

**Size.** Follow *Sizing a Project* in the `sampling-theory` skill and its
`references/sizing-proposal.md`. Name the goal that drives the size and what a smaller
sample would give up. Both rates and every group share are the researcher's to confirm; a
value they state themselves is saved with the source `entered`. When they size only some of
the goals, the paper names the ones left unsized.

**Compare the invites with the panel now**, before anything is written. When the plan needs
more people than the panel holds, or more in one category than the panel has there, say how
many are missing and settle it: more people, a wider margin, or a smaller study that says
what it cannot show.

**Who must be represented.** Agree the factors (age group, region) and the target share of
each category with its source; only characteristics recorded in the panel can be used. With
factors, the draw matches the shares (`selection_algorithm: "greedy"`, the default) or fills
them at random (`"random_constrained"`). With none, every eligible person has the same chance:
say so in the paper, and use `"random_constrained"`.

**Mode.** Read `design-campaign/references/mode-and-protocol.md`. Recommend one mode, or a
main mode and one for the people it misses, from who the population is, what the
questionnaire asks and what Askalot can run. Search the methodology library for the claim
you rest on and cite it by author, year and `paper_id`. A mode Askalot cannot run (paper,
for example) may be recommended only when labelled **off-platform**.

**Waves.** Ask what the study must show: a state at one time, or a change. One wave is the
default, and you say why: "Single wave, because ...". For a change, read
`design-campaign/references/waves.md`. In Askalot **a wave is a campaign**: several waves
are several campaigns in one project.

**Protocol.** From the same mode file: how people are invited, how many reminders and when,
an incentive if any, the start and end dates, and who may answer besides the drawn pool.

**Size again when a rate changed.** The mode and the waves can change the response rate the
size was planned with. When they do, have the researcher confirm the new rate, run
`plan_sample_size` with it and compare the invites with the panel again before section 3.

When the researcher answers "you decide", decide, mark the choice as your assumption in the
paper, and go on. The two rates and the group shares are the exception: never confirm those
for them.

## 3. Show the plan

Before you write anything, show one short table: size (completes, invites, the goal that
drives it), mode, waves, protocol, dates, and what is still open. Mark every value that is
your assumption. Ask whether to write it into the paper, and whether to build the draft
too. These are two answers: a yes to the plan is not a yes to creating a campaign.

## 4. Write the paper

Read the `paper-authoring` skill before the first write. Use
`mcp__plugin_askalot_askalot__edit_paper_unit` on two units only:

- `sampling_strategy`: the population and frame, the factors with their target shares and
  sources, the selection method, who is oversampled and why. Do not type the sample-size
  figures: `save_sizing_targets` writes the "Sample size" block. Call it when the researcher
  has approved the numbers, with `base_revision` from `plan_sample_size` and
  `confirmed_via: "agent"` only on values they stated or accepted. It changes the unit, so
  read the unit again before your own edit.
- `data_collection_plan`: the mode and its reason with the citation, the waves (or the
  sentence that says why there is one), the contact and reminder schedule, the incentive,
  the fieldwork dates, and the risks you see with what you would do about each.

`target_audience` is the Designer's unit. When the plan contradicts it, tell the researcher
instead of editing it. Then call `mcp__plugin_askalot_askalot__answerability_chain` and
report any goal the plan leaves unanswerable.

## 5. Build the draft, on a clear yes

Building the draft invites nobody. Ask the four choices the campaign has no default for,
unless the conversation settled them: whether it is a test (`is_test`, permanent), whether
people outside the pool may answer (`admits_volunteers`), whether respondents may answer in
their own AI assistant (`offers_ai_channel`, which needs an intro and a consent text), and
the interviewers when the mode is interviewer-led.

1. `create_sampling_strategy` with the factors and target shares the paper states, or an
   empty list when it states none.
2. `preview_pool_generation` with `requested_size` and `oversample_factor` exactly as
   `plan_sample_size` returned them. When `eligible_count` is below
   `effective_size` (the invites, not the completes) or `warnings` reports a shortfall, stop (without
   factors it always says that random selection was used and gives no score, which is expected):
   say how many people are missing. Stop too when `quality_details` shows a category far from
   its target share: the draw takes whom it finds, so a group with nobody in the panel is
   simply absent. And stop when a factor there has the `status` `unmeasurable`, or a warning
   says a factor was not counted: `quality_score` leaves it out, so even a score of 1.0 says
   nothing about that factor. Name it with its `unmeasurable_reason`. Settle each of these with
   the researcher first.
3. `generate_pool_from_strategy` with the same settings.
4. `create_campaign` with `status: "draft"`, the dates and the choices above.
5. `assign_pool_to_campaign`.

Then stop, and give the names and ids of the three, the numbers they hold beside the plan's,
the languages respondents will be offered (every complete translation of the questionnaire),
and what launching takes. Launching is a separate decision: `publish_qml_file` pins the
questionnaire version **and makes the campaign active**, `bulk_create_surveys` creates the
surveys, and `send_campaign_invitations` mails real people. That last one first answers a
preview with a `confirmation_token`; the researcher must see and approve the preview before
the token is used.

A researcher who wants to launch at once, with no draft to look at, needs only step 4 and
then one call: `prepare_campaign_fielding` creates the strategy, draws and assigns the pool,
publishes and creates the surveys, and stops before the invitations. Pass the plan's
`requested_size` as `target_size`, with its `oversample_factor` and the `selection_algorithm`
and `require_email` you agreed: without the factor it draws only as many people as the
completes needed. It shows no preview and accepts a short draw, so offer it only when the
comparison with the panel in section 2 found enough people in every category. When it returns,
read `unmeasured_factors` in `get_campaign_pool` and name every factor listed there to the
researcher before any invitation: the pool's score does not cover it. Choose it
instead of steps 1 to 3, never after them: it creates a Strategy and draws a pool of its own,
so the campaign would end up with a second one of each.

For several waves, build the first wave only. The later ones are in the paper, and are
created when their turn comes, from what the previous wave taught.

## When a call is refused

Report the refusal in its own words and what would clear it. Never work around it by leaving
out a value, picking a smaller size than the plan's or creating a second campaign.
