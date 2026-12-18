# Spatial Heterogeneity in Household Wealth in Bernalillo County

Analysis code for a multiscale geographically weighted regression (MGWR) study of
household wealth and locational suitability across Bernalillo County, New Mexico.

The study asks at what spatial scale each predictor of household wealth operates.
A single-bandwidth model forces every covariate to vary at one scale; MGWR estimates
a separate bandwidth per covariate, so locational suitability, household composition
and tenure are each allowed the scale the data support. The headline result is a
separation of scales: the fitted bandwidths span 43 to 1548 neighbours, a ratio of
36, and a model constrained to a uniform bandwidth is 174.6 AICc units worse.

| | |
|---|---|
| Units of analysis | 1,714 hexagonal cells |
| Study area | Bernalillo County, New Mexico, USA |
| Projected CRS | EPSG:26913 (NAD83 / UTM zone 13N) |
| Response | Rank-based household wealth index |
| Terms in the fitted model | 9 |
| Kernel | Adaptive bi-square |
| Bandwidth criterion | Corrected Akaike information criterion (AICc), golden-section search |
| Local inference | Covariate-specific adjusted critical values (da Silva and Fotheringham 2016), with Benjamini-Hochberg and Benjamini-Yekutieli corrections reported alongside |

## Status

This code accompanies a manuscript under revision at *Journal of Spatial Science*.
Results in the notebook's stored outputs are from the authors' own execution and are
the ones reported in the manuscript.

## Repository layout

```
notebooks/
  BernSpatial_Heterogeneity_Revised_R2.ipynb   the full analysis, 31 numbered blocks
data/
  README.md                                     what to place here and where it comes from
docs/
  block-index.md                                which block produces which figure and table
environment.yml                                 conda environment (recommended)
requirements.txt                                pip equivalent
CITATION.cff
LICENSE
```

The repository carries code only. No household records, no derived data and no
figures are committed: see `data/README.md`.

## Setting up

The geospatial stack (GeoPandas, libpysal, esda, spreg, mgwr) resolves far more
reliably through conda than through pip.

```bash
conda env create -f environment.yml
conda activate bernalillo-mgwr
jupyter lab
```

Pip users should install GDAL and PROJ system libraries first, then
`pip install -r requirements.txt`.

Python 3.10 or later. The notebook contains version-safe branches for
scikit-learn 1.9, which removed the `n_alphas` argument to `LassoCV`, and runs
under NumPy 2.x.

## Configuring paths

All input and output locations are set in **Block 0** and nowhere else. Four
assignments need to point at your own copies:

```python
geojson_path = r"...\BernData.geojson"                      # the analytical frame
out_dir      = r"...\SEA_Outputs"                           # tables and exports
fig_dir      = r"...\Figures"                               # figures
PLACE_SHP    = r"...\County_Address_Points.shp"             # street names for map labels
```

`PLACE_SHP` supplies place labels on the maps through its `STREETNAME` field. The
figures draw without it, with labels omitted.

Block 0 also fixes the random seeds, the thresholds and the sensitivity settings.
It writes them to a manifest that the manuscript reproduces verbatim, so changing
a value there changes the recorded provenance along with the result. The seeds as
published are 20261004 globally, 4812 for the cross-validation blocks, 20261216
for the detectability sweep and 70417 for the permutation-variability analysis.

## Running the analysis

Blocks run in order. Block 0 defines the shared helpers that every later block
calls, so it has to run first in any fresh kernel; several blocks raise a
`RuntimeError` naming the missing step rather than failing obscurely if it has not.

Three blocks dominate the runtime:

| Block | What it does | Order of magnitude |
|---|---|---|
| 13 | MGWR backfitting on the full sample | ~40 minutes |
| 25 | Bandwidth search under four alternative configurations | hours |
| 28 | Spatially blocked cross-validation, four model families | ~1 hour |

Block 25's interval-search scenario is the slow one. It is reported in the
manuscript as a completed sensitivity analysis; if it has to be interrupted, the
recovery cell that follows it assembles the tables from whichever scenarios did
finish, and will overwrite good tables with partial ones if run afterwards.

To regenerate figures alone, run Block 0 and then the figure blocks listed in
`docs/block-index.md`.

## Method notes

**Wealth index.** A rank-based index from a principal component over three coded
asset-stock fields, rather than the raw component scores, so that the response is
robust to the vendor's coding intervals.

**Spatial weights.** K-nearest-neighbour (k = 8) for the primary specification,
with Queen contiguity and an inverse-distance band carried through the
diagnostics as alternatives.

**Global comparators.** Ordinary least squares as a diagnostic benchmark, then
spatial lag, heteroskedastic spatial error, a combined model and a spatial Durbin
specification, all through `spreg`.

**Local inference.** Pointwise significance uses covariate-specific adjusted
critical values. Because 50.4 per cent of the local tests clear the nominal
threshold but only 32.1 per cent clear the adjusted one, and because every
surface's median pointwise interval exceeds its own interquartile range, the
coefficient maps are read as evidence of varying scale, not as a basis for
claiming where a relationship is stronger. That restraint is deliberate and is
argued in the manuscript.

**Sign reversals.** Classified under 320 threshold configurations, with a
detectability analysis that reports, for each surface, the smallest implanted
reversal the criteria would find with probability 0.8. One surface, length of
residence, admits no conclusion at any patch size, and is reported as such.

**Convergence.** Every specification attempted is written to a convergence
register with its status and, where it failed, the error returned. Failed
specifications are reported in the results rather than dropped.

## Citation

See `CITATION.cff`. Cite the manuscript once it appears; cite this repository for
the code itself.

## License

MIT, for the code. See `LICENSE`.
