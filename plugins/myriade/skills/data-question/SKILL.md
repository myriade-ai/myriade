---
name: data-question
description: Answer a question about the organisation's own data or business with the Myriade connector — a figure, a KPI, a trend, a breakdown, a comparison, why something moved, which table holds what. Use whenever Myriade's tools (myriade_search_workspace, myriade_query…) are connected and the person asks about their sales, customers, orders, stock, revenue or any business metric, even without naming Myriade.
---

# Answer a data question with Myriade

Myriade holds this organisation's databases, its catalog and its definitions.
For a question about their data it is the source: its definitions win over a
generic method, and its reports and alerts are what the team already knows.

## 1. Start from the organisation's context

If `myriade_list_databases` has not been called in this conversation, call it
before the first query: besides the database ids, its `context` carries what
Myriade's own chat starts from — the organisation's language, instructions and
memory, who the person is and their role. Apply it; do not restate it to the
person. `myriade_guide` explains Myriade itself: read it only when the person
asks about the product, not for a data question.

## 2. Search, and read what comes back in this order

One `myriade_search_workspace` call with every business word of the question.
Then, before any SQL:

1. **A term or metric** for the concept → its definition is the rule.
2. **A report** that answers the question. When it is fresh (`maintained`, or
   updated by a person in the last few days) and covers the period asked,
   answer from it: open it with `myriade_read`, give its figure, cite it, and
   query only what it does not cover. Do not rebuild a maintained report to
   check it unless the person asks or its figure contradicts something you saw.
   An older report still gives the method and the definitions: reuse them,
   recompute the numbers.
3. **An alert, check or topic** on the matter → it may already explain the
   move (a load that did not run, a store that stopped sending tickets). Say so.
4. **Tables** → read the 2–5 the query needs in one `myriade_read` call.

## 3. Query

- Aggregate in SQL. `myriade_query` returns at most 50 rows; never total,
  average or rank from rows marked `truncated`.
- Check the period the table actually covers (`MIN`/`MAX` of its date) when a
  result is empty or looks low: a modelled table can lag behind its sources.
- Check the alerts on both new and saved queries. Read the references with
  `myriade_read`. If `matched_alert_count` exceeds the preview, say how many
  were returned. With `alert_lookup_partial`, give only a lower bound and
  mention the incomplete check even if the list is empty. With
  `alert_lookup_failed`, the status is unknown.
- Give each query a short `title`: it is saved in Myriade under that name.

## 4. Answer

Once the figures are known, if available, call `myriade_show` once as the
last tool for up to five alerts, terms, metrics, reports and checks.
Use their exact search paths. Cite relevant alerts separately from checks
and explain quality warnings even for certified definitions.

Write the full answer after the call. Give the figure first, then the
definition, period and filters in one line. Keep it useful in text alone.
Cite the saved query via `query_url` and each resolved object via its
returned `url` when present. For a report use `/reports/<id>` only with
a known instance URL and the full report id. Otherwise give the name
or query id. A workspace path is not a browser URL. Never claim a card
appeared or cite an unresolved path as a verified source.

Name a Myriade object by its name in the app (the report « Point hebdo des
ventes », the topic « Ventes magasins »), not by its table or uuid alone.

## 5. What the work taught

When the data contradicted or completed the catalog — a stale model, a
column's real meaning, a join, a filter everyone needs — say it in one line and
offer to record it in Myriade. Write it only once the person agrees, after
reading the server's documentation skill
(`myriade_read_skill("catalog-documentation")`), which says which catalog tool
applies to their rights.

When the analysis is worth keeping or sharing, offer a Myriade report
(`myriade_create_report`) rather than a local file: the team finds it in
Myriade, with its queries. Make a local file (chart, spreadsheet) when the
person asks for a file.
