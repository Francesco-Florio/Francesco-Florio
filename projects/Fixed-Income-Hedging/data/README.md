# Curve Input

The notebook expects the local file `lseg_curve_6m_2026-10-21.xlsx` in this directory.

| Field | Required format |
| --- | --- |
| Source | Supplied LSEG six-month curve export |
| Worksheet | `Table` |
| Header | Excel row 2, read with `header=1` |
| Date column | `End Date`, stored as Excel dates |
| Value column | `Discount Factor`, positive dimensionless numbers |
| Reference date | 21 October 2026 |
| Node count | 30 |
| Original SHA-256 | `72ad0bf46ceb19b6dffafb7526f015f16465089b5efdbe88bf235f4b21d3f040` |

The analysis uses the exported dates and discount factors directly, with linear interpolation in log discount factors. See the notebook for the valuation and interpolation conventions.

Keep your authorised workbook in this directory for local execution. Excel exports are excluded from version control by `.gitignore`. The supplied archive contains no market-data redistribution permission.
