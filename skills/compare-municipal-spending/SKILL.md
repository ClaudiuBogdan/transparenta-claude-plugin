---
name: compare-municipal-spending
description: Compare Romanian municipalities' reported spending through Transparenta.eu when the user asks about public budgets and needs sources.
---

# Compare municipal spending

1. Use the Transparenta.eu connector tools that this plugin provides from `https://transparenta.eu/mcp` ([setup and documentation](https://transparenta.eu/connect/mcp)).
2. Resolve the names and fiscal codes (CUIs) of the municipalities with `search_reference_public_entities`. Confirm that each result is the municipality the user meant before comparing figures.
3. Call `get_budget_entity_snapshot` for each confirmed CUI and requested year. For example, use `{"cui":"4267117","year":2024}` for Municipiul București. Use the same report type for both observations.
4. Compare the returned spending figures only when the reporting periods, currency, and scope match. State the actual reporting period and flag partial periods. Say when a figure or its coverage is missing.
5. Cite the source named in the result and link the public entity page for each figure. Use the tool result's link or the known entity page with the selected year. For example, [Bucharest, 2024](https://transparenta.eu/entities/4267117?year=2024).
