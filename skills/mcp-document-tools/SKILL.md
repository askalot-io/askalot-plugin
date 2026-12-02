---
name: mcp-document-tools
description: Use when you need to discover, search, or read indexed documents via MCP tools, including reading a document section by section to answer a question completely. Covers list_indexed_documents, get_document_summary, get_document_outline, read_document_section, read_paper, search_documents, get_document_chunk, get_questionnaire_build_record, get_questionnaire_import_source, and a questionnaire's item inventory (get_questionnaire_inventory, save_inventory_items).
---

# MCP Document Tools Reference

## Scope

**Covers**: Document discovery, summary reading (per-document and project-level), document outlines and section reads, content search, chunk reading, and a questionnaire's build record and item inventory via Portor MCP server.

**Does not cover**: Document ingestion, indexing, or conversion.

## Available Tools

### list_indexed_documents

Lists all documents indexed in the customer's workspace. Call this early in the conversation to understand what sources are available.

**When to use**: At the start of a session to inventory available documents.

Each document is listed with its **document key**, such as `projects/<project-id>/report.pdf`. The other document tools name a document by that key: `get_document_summary(document_key)`, `get_document_outline(document_key)`, `read_document_section(document_key, section_id)`, `get_document_chunk(document_key, chunk_id)` and `search_documents(query, document_keys=[...])`. Copy the key exactly as listed; an unknown key is answered "Document not found" and nothing is searched.

### get_document_summary

Returns the per-document summary that the Armiger stitcher persisted on the `indexed_documents` row. The summary is a short Markdown body covering the document's scope, key topics, and operative facts; it is not a full retrieval and does not return chunks.

A document with no summary answers one italic sentence instead of failing, and the sentence says which of three cases it is: no summary was generated yet (the next workspace stitch writes it); the last attempt failed (the sentence gives the time); or the account the summary runs as has to finish its AI setup or sign in to its AI provider again (the sentence names whose account). In all three the document's text is still searchable with `search_documents`. Pass the sentence on as a status; do not present it as the document's content.

**When to use**: To get a one-shot orientation on a document before deciding whether to search it.

### get_document_outline

Lists a document's sections: `get_document_outline(document_key, page=1)`. Each line gives the section id (`s1`, `s2`, ...), its title, the pages it spans when the document has pages, how many passages it holds and a one-line summary, indented by level. Sections follow the document's headings; a document without headings is divided into page ranges or into runs of consecutive passages, and the answer says which. A section includes its subsections, and the top-level sections together cover the whole document exactly once. A long outline is split into pages of 150 sections; the answer names the next page.

A document whose outline is not built yet, or that was indexed before outlines existed, answers one sentence saying so; search it meanwhile. Section summaries are written after the outline, on the same account as the per-document summary; until they are, the outline says they are missing and why.

**When to use**: To decide which parts of a document answer a question before searching or reading, and as the map for reading a document section by section.

### read_document_section

Reads one section in reading order: `read_document_section(document_key, section_id, page=1)`, with an id the outline (or the document list in your prompt) gave. The text is the document's own, passage after passage, the section's subsections included. A long section is split into pages of whole passages, up to 30,000 characters each; the answer names the next page. An id that is not a section of that document answers "Section not found".

**When to use**: To read a part of a document the outline named, and to check a document completely (below).

### Answering a question that needs every passage

A search returns the best ten passages for a query and cannot show that something is absent or that a list is complete. For questions such as "every obligation the regulation places on processors" or "is X mentioned anywhere", read the document section by section instead:

1. `get_document_outline(document_key)` and take the top-level sections (level 1, no indentation); they cover the document once.
2. Give each top-level section to its own sub-agent (one Agent call per section, issued together) with the question and the instruction to read it whole with `read_document_section`, every page, and to answer only from that text with the passages quoted and their section ids, or to say the section has nothing.
3. Combine the answers yourself: merge duplicates, keep each finding's section id, and state which sections had nothing, so the reader sees the whole document was checked.

Without sub-agents, read the top-level sections in turn yourself. Skip sections only when the outline's summaries rule them out, and say which you skipped.

### read_paper

Returns the project's research paper — its chapters as assembled text, plus the per-unit map you edit against. Signature: `read_paper(project_id, chapter_id=None, unit_key=None)`; supply at most one of `chapter_id` and `unit_key`, since a unit belongs to exactly one chapter.

```
{"success": true, "project_id", "scope",
 "chapters": [{"chapter_id", "title", "content", "written", "unit_keys"}],
 "units": {"<unit_key>": {"body", "anchor_basis", "base_hash", "content_hash",
                          "written", "version_number", "provenance",
                          "agent_kind", "stale", "stale_since"}}}
```

`base_hash` is the read token `edit_paper_unit` requires — an edit with no token, or a stale one, is refused. Injected paper context is a cache, **not** a read token: call `read_paper` for a current `base_hash` before every edit.

`anchor_basis` is what an anchored edit matches against. For a unit nothing has written yet it is an invisible sentinel comment, and anchoring `old_string` on that sentinel is how you write a unit's first content — an unwritten unit is present in the map, not absent from it.

A body over the inline threshold comes back as `{"success": true, "download_url", "size_bytes", "note"}` instead. Fetch it or narrow the read; content is never truncated.

The project-level stitched summary — the one-page synthesis spanning every indexed document — is a **unit of this paper**, not a document tool: read it with `read_paper(project_id, unit_key="source_material")`. It is a paper unit like any other, carrying the same `written`, `base_hash` and `stale` / `stale_since` fields.

`source_material` is the one unit `stale` is ever set on. When a stitch run fails, the stitcher leaves the previous good body in place and sets `stale_since` on the unit; the body you read is then the last *successful* synthesis, not a description of what is indexed now. So when the unit's `stale` is true, tell the user the summary is out of date rather than presenting the body as current.

**When to use**: once per session to anchor what the project is about, and again before every edit, for the token.

### search_documents

Searches document content for topics, scales, definitions, or requirements across documents: `search_documents(query, document_keys=None, max_results=10)`. Each passage names the section it is in (`Section: s4 — title`) when the document has an outline. The search is semantic: passages are found by vector similarity and ordered by a reranker, so it finds conceptually related content as well as literal matches, but it is not an exact keyword or phrase match. `query` needs at least 2 characters and `max_results` is 1 to 10. Each passage is shown whole, with its file, document key and chunk id, up to 30,000 characters of passage text per answer; the first passage is always shown. A passage that does not fit is listed under "Not shown" by its key and chunk id; read it whole with `get_document_chunk`. A search scoped by `document_keys` looks among the workspace's best matches for the query, so a named document with no passage among them answers that none was found: try a more specific query, or `get_document_summary`. Without `document_keys` the search covers one workspace: the project the session is bound to, or, for a session bound to none, your own uploads that belong to no project. To search a specific project's documents from such a session, pass their keys.

**Best practices**:
- Prefer 2-5 word topic phrases over single keywords
- Avoid long natural-language questions
- Optionally limited to `document_keys` from `list_indexed_documents`
- Batch related searches: issue multiple calls in a single response

**When to use**: To find specific content across all indexed documents.

### get_document_chunk

Reads one passage of a document whole: `get_document_chunk(document_key, chunk_id)`, with the key and chunk id a search printed. A chunk id that is not a passage of that document answers "Chunk not found". Use it for a passage the search listed but did not show, or to quote one exactly.

**When to use**: To read a passage a search named.

### get_questionnaire_build_record

Reads what a questionnaire's build record records: `get_questionnaire_build_record(questionnaire_id)`. A build record lists every question before any QML existed, with the routing, the checks and a scope table of what was kept and what was left out; a new questionnaire is created from one, designed or imported. The answer is a summary of it, not the whole build record (`in` and `out` are counts of the source units kept and left out):

```
{"success": true, "questionnaire_id", "build_record_version_id",
 "describes_version_id", "describes_version_number",
 "id_map": [{"source_id", "qml_id"}],
 "invented": [{"qml_id", "predicate", "hint"}],
 "report": {"scope": {"in", "out", "out_units": [{"unit", "reason"}]},
            "import": <the import report, or null>}}
```

- `id_map` pairs each printed (or planned) question id with the QML item it is asked under.
- `invented` lists the checks the source did not state as hard rules, which the build record stage added.
- `out_units` names every source unit left out, with why.

The build record is written once, with version 1, and never changes: `describes_version_number` is 1, and later saves change the QML and the item inventory, never the build record. Read it as a dated record of version 1, `get_qml_content` as the questionnaire now, and `get_questionnaire_inventory` as what its items are meant to measure now. Access follows the same Project checks as `read_paper`. A questionnaire created without one answers `build_record_not_found`; an unknown or unreachable id answers `not_found`.

**When to use**: To explain where an imported questionnaire's items came from, which checks were invented, or what the import left out; or to compare the current QML against what version 1 was built from.

### get_questionnaire_import_source

Reads the source a PDF import read: `get_questionnaire_import_source(questionnaire_id, from_page=1, max_chars=32000)`. A questionnaire imported from a PDF keeps it as one Markdown document, answers already removed, each page opened by a marker `<!-- page N printed="36" read_by="text_layer" -->` (`N` is the page of the file, `printed` the number printed on it when there is one, `read_by` `text_layer` or `vision`). The build record's `page` fields are these `N`.

```
{"success": true, "questionnaire_id", "front_matter", "pages",
 "content", "next_page"}
```

- `front_matter` names the file, its page count, the pages read by vision and the normalizer's counts (answers discarded, running headers and footers dropped, printed page numbers found).
- `content` holds whole pages from `from_page` until about `max_chars` (1000 to 100000), never a cut page; a single page over the budget comes whole. Call again from `next_page` until it is null.

The document is written once, with the questionnaire, and never changes. Access follows the build record's checks. A questionnaire not imported from a PDF (written by hand, designed, or imported from Markdown, which is not kept) answers `import_source_not_found`; an unknown or unreachable id answers `not_found`, and a `from_page` below 1 or a `max_chars` outside its range `invalid_request`.

**When to use**: To check an imported question, a routing instruction or an invented check against the page the import read it from; start at the page the build record names.

### get_questionnaire_inventory

Reads a questionnaire's item inventory: `get_questionnaire_inventory(questionnaire_id, include_wording=False)`. The inventory states what each item is meant to measure and nothing else: wording, labels, codes, scales and conditions stay in the QML. It is one living document per questionnaire, changed entry by entry as the questionnaire changes. It is not the build record: the record of a first build or an import (printed question numbers, invented checks, the import report) is read with `get_questionnaire_build_record`.

```
{"success": true, "questionnaire_id", "exists", "version_id", "version_number",
 "updated_at", "qml_version_id",
 "items": [{"item_id", "wording", "construct", "kind", "kpis", "purpose",
            "reversed", "origin": {"mode", "instrument", "item"},
            "rows": [{"position", "wording", <the facts that row states>}]}],
 "warnings": [{"type", "item_id", "message"}],
 "warnings_unavailable"}
```

- `construct` names what the item measures; `kind` is one of `opinion`, `feeling`, `behaviour`, `evaluation`, `intention`, `knowledge`, `fact`; `kpis` holds the paper's KPI tokens the item collects data for; `purpose` (`screening`, `demographics`, `routing`, `administrative`) stands in for a construct on an item that serves no KPI; `reversed` marks a reverse-worded statement; `origin` says whether the wording is `new`, or `verbatim` or `adapted` from a named instrument's item.
- `rows` lists, for a battery asked as one item, the rows that state a fact of their own, by position counted from 1; a fact a row does not state is its item's.
- `wording` is filled only with `include_wording=true`, read from the current QML at that moment and never stored. Every row of a battery is then listed, so a position can be matched to its statement.
- `warnings` lists where the inventory and the current QML (`qml_version_id`) disagree: `item_without_entry` (the QML asks an item with no entry), `entry_without_item` (an entry, or a row of one, names nothing the QML asks), `intent_missing` (an entry states no kind, or neither a construct nor a purpose) and `rows_changed` (a battery's rows are not the ones its row facts were stated against). None of them blocks a save or a publish.
- A questionnaire with no inventory is a normal answer: `exists` false, `version_id` null, no items, and one `no_inventory` notice in `warnings`.
- `warnings` is null when the QML could not be loaded for the comparison, and `warnings_unavailable` says why; the entries are still answered.

`version_id` is the `base_version_id` a save names. An unknown or unreachable id answers `not_found`.

**When to use**: Before changing a questionnaire, to see what its items are meant to measure and what has to be reconciled; and to find the items behind a construct or a KPI.

### save_inventory_items

Changes a questionnaire's item inventory by entries: `save_inventory_items(questionnaire_id, base_version_id, qml_version_id=None, upsert=[], remove=[], rename=[])`.

- `rename` moves an entry to a new item id whole, each `{"from": <item id>, "to": <item id>}`. It is applied first, then `remove`, then `upsert`.
- `remove` lists the item ids whose entries are deleted.
- `upsert` lists entries, each `{"item_id", "construct", "kind", "kpis", "purpose", "reversed", "origin": {"mode", "instrument", "item"}, "rows": {"<position>": {<facts>}}}`. An entry replaces that item's entry whole, so send every fact of the entry, not only the changed one.
- `base_version_id` is the `version_id` the read or your last save answered, and `null` when the read answered `exists` false. It is required on every save.
- `qml_version_id` is the `qml_version_id` the read answered: the QML whose rows the row positions of this save were chosen against. Pass it with every save that states `rows`. Row facts are then recorded against that version's rows, so rows reordered since are reported as `rows_changed`; the save is never refused because the QML moved on. Without it they are recorded against the QML stored at the moment of the save.
- An upsert whose `rows` equal the stored entry's keeps them recorded against the rows they were stated for, so changing another fact of the entry never clears `rows_changed`. Add `"rows_confirmed": true` to the entry to record unchanged row facts against the rows of `qml_version_id`; it is never stored, and is refused on an entry without `rows`.

The answer has the shape of the read, with the new `version_id` and the warnings after the change. A save applies entirely or not at all:

- `inventory_refused`: at least one entry was refused and nothing was written; every refused entry is named with its problem. A key that belongs to the QML (wording, labels, codes, a scale, an answer type, a condition) is refused by name, as are an unknown kind or purpose and an `adapted` or `verbatim` origin that names no instrument. Fix each and save again.
- `inventory_conflict`: the inventory is at another version than the one named, and nothing was written. Read it again and re-apply the change to what that read answers; it is never merged for you.
- `qml_version_unknown`: `qml_version_id` is not a version of this questionnaire's QML, and nothing was written. Pass the `qml_version_id` the read answered.
- A sealed organization, or a reach that only reads, refuses the save; retrying does not change that.

An entry for an item the QML does not ask yet is saved and listed under `warnings`: a meaning is stated before its item is written. An entry that states row facts before its rows are saved reads as `rows_changed`; after the QML save, restate its row facts or save it with `rows_confirmed`, naming the `version_id` the QML save answered as `qml_version_id`.

**When to use**: To state what a new or changed question measures before saving its QML, to move an entry with a re-identified item, to remove the entry of a removed item, and to reconcile the warnings a read reports.

### The inventory on create, save and publish

- `create_questionnaire(..., build_record=..., inventory=[...])` takes the same entries `upsert` takes and stores them as inventory version 1 together with the questionnaire. An entry that does not validate refuses the whole create with `inventory_invalid:`, naming each one. The answer carries `inventory_version_id` and `inventory_warnings`. The object a first build or an import was made from goes in `build_record`, never in `inventory`.
- The answer of a QML save (inline or by upload) and of `publish_qml_file` carries an `inventory` block, `{"exists", "version_id", "warnings": {<type>: <count>}}`, counted against the version just saved or published; `warnings_unavailable` stands in for `warnings` when they could not be computed. A non-zero count is a prompt to read the inventory, never a failed save or publish.

## Efficiency Guidelines

- **Anchor with summaries first**: `read_paper` once, then `get_document_summary` for the two or three documents you actually need to dig into.
- **Batch related searches**: When you need to search for multiple topics, issue all `search_documents` calls in a single response rather than one at a time
- **Minimize iterations**: Aim to complete analysis in 5-7 tool calls total
- **Prefer broad topic searches**: a search shows whole passages, so `get_document_chunk` is needed only for a passage listed under "Not shown"
- **Use the outline to aim**: the section ids in your prompt or from `get_document_outline` tell you which section to read with `read_document_section` instead of searching repeatedly
- **Completeness needs sections, not searches**: see "Answering a question that needs every passage"
