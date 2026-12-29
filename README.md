# summit-unc — measurement operator for accessibility-derived promoter coordinates

`summit-unc` treats an ATAC-seq summit as a **measurement**. It reads a coverage track and a BED of
promoter windows and writes one record per promoter: the operator label, resampling s.d., the 95 %
resampling box, the half-height domain, boundary s.d., construct length, risk label and an
`anchor_ok` flag.

This repository hosts the operator and the desktop software (v0.2.1):

| Component | Where | What it is |
|---|---|---|
| `summit-unc` (CLI + MCP server) | `01_summit-operator-mcp.zip` in the repo root; also attached to the [v0.2.1 release](https://github.com/1230lzy/summit-unc/releases/tag/v0.2.1) | measurement operator: `summit-unc predict`, `run`, `sweep`; stdio MCP server; tests |
| SummitDesigner V0.66 (desktop workbench) | `04_summit-designer.zip` attached to the [v0.2.1 release](https://github.com/1230lzy/summit-unc/releases/tag/v0.2.1) | Windows viewer/designer around the same kernel: coverage curve, domain, summit, construct map, record table, export |

## Quick start (operator)

```bash
# unzip 01_summit-operator-mcp.zip
pip install -r requirements.txt
python test_label_grid.py       # label-coordinate tests
python smoke_test.py            # end-to-end smoke test
python mcp_server.py            # stdio MCP server
```

The operator derives the window offset from the bin grid, `(width - 1) / 2`: on the default
301 bp window with 50 bp bins the half-window is 150 bp.

## Conventions (what the record means)

- `label_bp`: centre of the winning 50 bp bin, bp relative to the window centre, mirrored on the
  minus strand.
- `sd_bp`: s.d. of the resampled labels across draws (Poisson resampling at the stated scale).
- `box95_*`: 2.5 / 97.5 percentiles of the resampled labels — a **resampling interval**, not a
  confidence interval for the true TSS.
- `domain_*`: outermost bin centres whose observed rate is at least half the window maximum.
- `construct_bp`: domain + 1.96 x (left boundary s.d. + right boundary s.d.).
- `anchor_ok`: 95 % box width <= domain width **and** both box endpoints lie inside the domain.
- `risk`: strong / weak / undetermined.

For minus-strand windows, `box95_*`, the half-height domain and `boundary_sd_*` are reported in the
gene-oriented frame (mirrored), matching `label_bp` (fixed in 0.2.1).

## Version

0.2.1 (2026-12). Change log: `CHANGELOG.md` inside `01_summit-operator-mcp.zip`.
