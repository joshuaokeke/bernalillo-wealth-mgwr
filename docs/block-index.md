# Block index

Which block produces which output. Table names are written to `out_dir` as CSV,
figure names to `fig_dir` as both a 360 dpi PNG and a vector PDF.

Block 0 must run first in any fresh kernel: it defines the configuration, the
seeds and the shared figure and table helpers that every later block calls.

## Figures

Only six cells draw. To regenerate the figure set without refitting anything,
run Block 0 and then these, in order.

| Block | Figures |
|---|---|
| 8b | `figure_contiguity_structure` |
| 20 | `fig_frame_and_support`, `fig_wealth_index_construction`, `fig_vif_before_after`, `fig_predictor_surfaces`, `fig_observed_predicted_residual`, `fig_fit_diagnostics`, `fig_lisa_clusters`, `fig_moran_scatter`, `fig_bandwidths`, `fig_local_fit_and_conditioning`, `fig_coefficient_surfaces`, `fig_coefficient_distributions`, `fig_bandwidth_sensitivity`, `fig_geographic_context`, and a merged `All_Figures.pdf` |
| 21, final map | `fig_predicted_wealth_modified` |
| workflow cell, following Block 21 | `fig_study_workflow` |
| 30 | `fig_sign_reversal_robustness`, `fig_bandwidth_configuration`, `fig_out_of_sample`, `fig_implied_effects` |

Block 20 appends to a figure registry that Block 29's manifest reads. The registry
accumulates within a kernel, so running Block 20 more than once without rerunning
Block 0 duplicates its entries in `table_figure_index` and in `All_Figures.pdf`.

## Tables by block

| Block | Tables |
|---|---|
| 1. Frame, CRS, centroids | `table_variable_registry`, `table_coding_resolution`, `table_sentinel_treatment` |
| 2. Observation support | `table_observation_support`, `table_frame_composition` |
| 3. Wealth index | `table_wealth_index_loadings`, `table_wealth_index_variance`, `table_wealth_index_resolution` |
| 4. Descriptives and provenance | `table_descriptive_numeric`, `table_descriptive_categorical`, `table_temporal_alignment`, `table_frame_composition` |
| 5. Candidate design matrix | `table_variable_encoding`, `table_term_identification` |
| 6. Collinearity audit | `table_collinearity_audit`, `table_collinearity_attribution`, `table_aliased_terms`, `table_vif_audit_stages` |
| 7. Screening and reduction | `table_variable_screening_log`, `table_lasso_selection`, `table_accessibility_components`, `table_unconsolidated_specification`, `table_final_term_identification`, `table_vif_final` |
| 8. Spatial weights | `table_weights_specification` |
| 9. Exploratory spatial analysis | `table_moran_global`, `table_moran_predictors`, `table_lisa_counts`, `table_correlation_final` |
| 10. OLS benchmark | `table_ols_coefficients`, `table_ols_diagnostics`, `table_ols_residual_autocorrelation`, `table_ols_specification_guidance` |
| 11. Global spatial models | `table_global_spatial_models`, `table_global_spatial_coefficients`, `table_global_spatial_impacts`, `table_identification_strategy` |
| 12. GWR | `table_local_coefficients`, `table_local_variation`, `table_spatial_variability`, `table_model_comparison` |
| 13. MGWR | `table_mgwr_fit`, `table_mgwr_bandwidths`, `table_mgwr_coefficient_summary`, `table_mgwr_local_inference`, `table_gwr_mgwr_comparison` |
| 14. Local collinearity | `table_local_vif_summary`, `table_local_condition_number`, `table_local_variance_decomposition`, `table_local_correlation_summary`, `table_local_collinearity_attribution`, `table_terms_excluded_locally`, and the full surfaces as `local_vif.csv`, `local_correlations.csv`, `local_variance_decomposition.csv` |
| 15. Sign-reversal validation | `table_sign_reversal_validation`, `table_sign_reversal_conditioning` |
| 16. Bandwidth sensitivity | `table_bandwidth_sensitivity`, `table_nonstationarity_evidence`, `table_surface_stability` |
| 17. Robustness | `table_robustness_scenarios`, `table_robustness_agreement`, `table_robustness_verdicts`, `table_weights_sensitivity` |
| 18. Geographic context | `table_coefficients_by_zone`, `table_zone_coefficient_tests` |
| 19. Model comparison | `table_model_comparison`, `table_model_comparison_note` |
| 21. Consolidated exports | `table_output_manifest`, `table_reviewer_evidence_map` |
| 21, final map | `table_study_workflow` |
| 22. Multiple testing | `table_multiple_testing`, `table_multiple_testing_agreement`, `table_multiple_testing_totals` |
| 23. Reversal thresholds | `table_sign_reversal_threshold_sweep`, `table_sign_reversal_threshold_frontier` |
| 24. Reversal detectability | `table_reversal_detectability`, `table_reversal_minimum_detectable` |
| 25. Bandwidth configurations | `table_bandwidth_configuration_sensitivity`, `table_bandwidth_by_configuration` |
| 26. Local uncertainty | `table_local_uncertainty`, `mgwr_local_intervals.csv` |
| 27. Permutation variability | `table_permutation_variability`, `table_permutation_verdict_stability` |
| 28. Out-of-sample prediction | `table_out_of_sample_comparison`, `table_out_of_sample_by_fold`, `table_out_of_sample_support`, `out_of_sample_predictions.csv` |
| 29. Manifest and register | `table_reproducibility_settings`, `table_software_versions`, `table_specification_provenance`, `table_penalty_and_folds`, `table_convergence_register`, `table_output_manifest` |

## A note on Block 25

Block 25 fits the bandwidth search under four alternative configurations and takes
hours, the interval-search scenario above all. The cell immediately after it is a
recovery cell: it assembles the configuration tables from whichever scenarios
finished, for use when the search has to be interrupted.

Run it only in that case. Run after a completed Block 25 it overwrites the
complete tables with partial ones, which then disagree with the manuscript.

## Cross-validation support

Block 28 holds out spatial blocks, which can leave an interior held-out unit
farther from any training unit than the tightest fitted kernel reaches. Such a
unit has no local support and its prediction is reported as missing rather than
as a number, with the retained share stated in
`table_out_of_sample_support`. Model comparison is made on the locations that
every model predicted. Raising `cv_blocks` from 25 improves the supported share
at the cost of a weaker spatial separation between training and held-out data.
