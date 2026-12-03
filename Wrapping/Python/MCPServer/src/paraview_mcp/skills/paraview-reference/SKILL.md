---
name: paraview-reference
description: Use as starting point when investigating and debugging ParaView Python patterns and API references.
---

# ParaView reference

Use the pattern that fits the user's request. Avoid parallel code execution calls against ParaView where possible, prefer to run serial python execution tool calls.

- **Inspect data** — source or output → metadata, arrays, or bounds. [Understanding data](https://docs.paraview.org/en/latest/UsersGuide/understandingData.html)
- **Transform data** — input → filter and properties → output. [Filtering data](https://docs.paraview.org/en/latest/UsersGuide/filteringData.html)
- **Change a display** — source + view → representation → display properties. [Displaying data](https://docs.paraview.org/en/latest/UsersGuide/displayingData.html)
- **Export a result** — dataset or view → output format → destination. [Saving results](https://docs.paraview.org/en/latest/UsersGuide/savingResults.html)

If code execution fails twice for the same operation, use the error to look up the relevant pattern in the documentation for the running ParaView version before trying again. For exact calls and properties, consult the [Python API reference](https://www.paraview.org/paraview-docs/latest/python/) or [Python Trace](https://docs.paraview.org/en/latest/UsersGuide/introduction.html#tracing-actions-for-scripting).
