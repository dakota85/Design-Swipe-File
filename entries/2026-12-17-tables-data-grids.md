---
title: "Tables and data grids: AG Grid"
url: https://www.ag-grid.com
date: 2026-12-17
added_by: smithkyle85
type: library
verdict: caution
summary: "AG Grid, its skills and MCP server: what is free vs paid, and why to weigh it carefully for dense data apps."
tags:
  - data-table
  - components
  - dashboard
images: []
---

## What it is

AG Grid, its skills repo and its MCP server, reviewed for dense data tables.

Review notes from the original list: AG Grid's skills' scripts folder, and what its MCP server sends to its search service, were not read.

## Why it's good

The review leans toward keeping your own tables and virtualizing a single slow table rather than adopting AG Grid.

## Resources

| Resource | What it is | Useful for | Watch out for |
| --- | --- | --- | --- |
| [AG Grid](https://www.ag-grid.com), with [ag-grid/skills](https://github.com/ag-grid/skills) and its [MCP server](https://www.ag-grid.com/react-data-grid/mcp-server/) | A bought-in table component. Free part (MIT): scrolling tens of thousands of rows, sorting, simple filters, cell editing, pinned columns, CSV. Paid part (about $999 a developer): grouping, totals, Excel export, copy and paste, the column menu, master/detail. The skill covers version upgrades only; the MCP server looks up AG Grid's docs | Weigh it carefully. It replaces your own tables and the shared pieces built on them (stripes, phone columns, rows that open, a columns menu, density), the parts a dense app wants most are paid, and it is a large download. If one table is too slow, virtualize that table alone (financial-ui-patterns says the same, and to avoid AG Grid unless pivots or cell editing are needed) | `claude mcp add ag-mcp` and `npx skills add` reach the network: the MCP server reads the project's package.json and sends searches to AG Grid's service |

## Notes / what to borrow

See the "Useful for" and "Watch out for" columns above. The "Watch out for" caveats are part of the review: check them before installing, connecting or copying anything.
