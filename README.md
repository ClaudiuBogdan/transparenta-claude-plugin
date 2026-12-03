# Transparenta.eu for Claude

Transparenta.eu publishes Romanian public records in one searchable place: local and national budgets, public procurement, companies, legislation and territorial reference data. This plugin connects Claude to the public Transparenta.eu MCP server over Streamable HTTP at `https://transparenta.eu/mcp`. No account or API key is needed, and every tool is read-only: Claude can look up and compare public figures but cannot change any record.

The plugin also bundles one skill, `compare-municipal-spending`. It guides Claude to confirm each municipality by its fiscal code (CUI), compare spending only when reporting periods, currency and scope match, state the actual reporting period, flag partial or missing figures, and cite the source and public entity page for every number.

## What is included

- `.claude-plugin/plugin.json` — the plugin manifest.
- `.claude-plugin/icon.png` — the Transparenta.eu brand icon (1254 × 1254 PNG).
- `.mcp.json` — the single remote MCP server, `https://transparenta.eu/mcp`.
- `skills/compare-municipal-spending/SKILL.md` — the sourced spending comparison skill.
- `LICENSE` — Apache License 2.0.

The plugin contains no hooks, scripts, runtime downloads or credentials.

## Example prompts

1. **Public budget:** "Compare the reported spending of Municipiul București (CUI 4267117) in 2023 and 2024. Use the same report type for both years, state each reporting period and link the source pages."
2. **Direct procurement:** "Show one recent direct purchase finalized in 2024 by Municipiul București (CUI 4267117). Give its counted amount excluding VAT if available, and link its source record."
3. **Territory lookup:** "Which administrative unit has SIRUTA code 179132, and what type of unit is it?"

Data releases can revise figures; answers should quote the period and release the tool returns.

## Links

- Connection guide and documentation: <https://transparenta.eu/connect/mcp>
- Support: <https://forum.transparenta.eu/c/site-feedback/2>
- Privacy policy: <https://transparenta.eu/privacy>
- Terms: <https://transparenta.eu/terms>
