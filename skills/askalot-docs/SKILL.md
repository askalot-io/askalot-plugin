---
name: askalot-docs
description: Use when a customer asks how the Askalot product works, wants a page to read or send to a colleague, or needs a term, a workflow, a threshold table or the QML reference explained in plain language. Finds and reads the pages of Askalot's public documentation.
---

# Askalot Documentation

Read the public documentation through the Askalot connector:

- `mcp__plugin_askalot_askalot__search_documentation` finds pages by words.
- `mcp__plugin_askalot_askalot__get_documentation` reads one page by its path.
- `mcp__plugin_askalot_askalot__list_documentation` lists every page.

The tools name a page by its path, not by its web address. When the customer wants a page to
send on, give its title and the text they need, and say you have no link; never make up an
address.

Start here:

| The customer asks about | Page |
|---|---|
| Where to begin, what a Project, Campaign or Pool is | `getting-started/quick-start.md`, `getting-started/glossary.md` |
| Writing a questionnaire by hand, what QML can express | `guide/qml-syntax.md` |
| Running a campaign from start to finish | `guide/campaign-management.md` |
| Bronze, Silver and Gold, weighting, export formats | `guide/data-analysis.md` |
| What a quality figure means and its thresholds | `guide/quality-metrics-reference.md` |

The pages are written for people. For your own work use the skills: `qml-syntax` to
write QML, `campaign-strategy` and `mcp-campaign-tools` to run a campaign,
`data-quality` to judge results. Where a page and a skill disagree, trust the page: it
is updated with the product, a skill with the plugin.
