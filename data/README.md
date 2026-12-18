# Data

No data is committed to this repository.

## What Block 0 expects

| Variable | File | What it is |
|---|---|---|
| `geojson_path` | `BernData.geojson` | The analytical frame: 1,714 hexagonal cells over Bernalillo County, each carrying the aggregated household fields and the locational-suitability measures. Projected to EPSG:26913. |
| `PLACE_SHP` | `County_Address_Points.shp` | County address points, used only for the `STREETNAME` field that labels the maps. Optional; figures draw without it. |

## Provenance and availability

The household fields derive from a licensed commercial extract. The terms under
which it was obtained, together with protections appropriate to household-level
information, prevent redistribution here. The processed frame, the harmonised
variables and the model outputs can be made available on reasonable request,
subject to those terms, through the corresponding author.

Everything downstream of the frame is reproducible from the notebook: the derived
tables that underlie every figure and table in the manuscript are written to
`out_dir` by the same code that produces the figures.

The county address points are public and distributed by Bernalillo County.

## Outputs

`out_dir` and `fig_dir` are created on demand and are not tracked. Block 29 writes
a reproducibility manifest and a convergence register into `out_dir`, which
together record the package versions, the seeds, the encoding of every categorical
field, the cross-validation fold structure, the selected lasso penalty, the exact
settings of every sensitivity analysis, and every specification attempted with its
convergence status.
