# summit-unc — measurement operator for accessibility-derived promoter coordinates

`summit-unc` treats an ATAC-seq summit as a **measurement**. It reads a coverage track and a BED of
promoter windows and writes one record per promoter: the operator label, resampling s.d., the 95 %
resampling box, the half-height domain, boundary s.d., construct length, risk label and an
`anchor_ok` flag.

This repository hosts the v0.2.1 paper release; the five archives are attached to the
[v0.2.1 release](https://github.com/1230lzy/summit-unc/releases/tag/v0.2.1).

## Release assets (v0.2.1)

| Asset | What it is |
|---|---|
| `01_summit-operator-mcp.zip` | `summit-unc` CLI and stdio MCP server (v0.2.1) |
| `02_supplementary.zip` | Additional file 1 (Figures S1-S3, Tables S1-S10) + verification tables |
| `03_reproduction.zip` | Reproduction package: code, frozen arrays, analysis outputs |
| `04_summit-designer.zip` | SummitDesigner V0.66 desktop workbench (Windows) |
| `05_paper.zip` | Manuscript (EN/ZH, md + docx), figures, tables |

The three small archives are also committed in this repository root.

## Quick start

```bash
# CLI
pip install -r requirements.txt        # numpy, pandas (inside 01_summit-operator-mcp)
python -m summit_unc.cli --help

# MCP server (stdio)
python mcp_server.py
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

## Key results at a glance

- Resampling intervals are repeatability intervals: on the held-out chromosome they cover 53.2 % of
  observed plateau centres (nominal 95 %); chromosome-held-out calibration needs 130-132.5 bp.
- Against human FANTOM5 CAGE TSS (K562/HepG2/MCF-7/NA12878): a single-library summit is a median
  ~100 bp away; a 4-cell-line mean is ~58.5 bp, and ~53.4 bp after chromosome-held-out bias
  correction. The nominal 95 % resampling interval covers only 27.7-38.8 % of CAGE TSS.
- The half-height domain is search-window bound: 81.3 % of domains touch the edge at +/-150 bp.
- A sub-pixel (parabolic) estimator halves resampling s.d. (20.12 -> 9.77 bp) but does not improve
  accuracy against CAGE TSS.

## Version

0.2.1 (2026-12). See `CHANGELOG.md` inside `01_summit-operator-mcp.zip`.

## Citation

See `CITATION.cff` inside `01_summit-operator-mcp.zip` (author/repository fields still to be filled
for the manuscript).
