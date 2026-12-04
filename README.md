# Do Time-Series Foundation Models Beat a Bias-Corrected HAR?
## Evidence from Cocoa and Coffee Futures Volatility

Replication code for Forecasting manuscript **forecasting-4691646, revision R1**.

## Contents

- `notebooks/replication_cocoa_coffee_R1.ipynb`: Colab v6 replication notebook.
- `forecasts/`: one CSV per market with 860 forecast origins (3 January 2023 to 30 April 2026). Volatility predictions are on the log scale; `dir_` columns are model probabilities of a positive 21-day return. These files omit realized outcomes, the random walk and momentum baselines, the unconditional direction baseline, and the residual variance. The original source data and the original forecast workbook are not included.
- `results/`: aggregate CSV tables for Tables 1–8 and A1–A12, named by their numbering in R1. Table A8 was recomputed from the final workbook. Table 8 assembles the single baseline and sensitivity rows from the robustness summary and rolling-window outputs. Table exports may retain labels or significance markers used by the notebook.

### Reproduction

1. Open `notebooks/replication_cocoa_coffee_R1.ipynb` in Google Colab. Use a GPU runtime when recomputing foundation-model forecasts. The first cells install the additional packages and mount Google Drive.
2. Use an authorized copy of the assembled input CSV. Set `BASE_DIR` or use the default folder, `MyDrive/articulo_commodities_fm`. Place `dataset_maestro_cacao_cafe_brent_enso_cot.csv` in its `datos/` subfolder. The notebook reads this preassembled table rather than downloading or reconstructing the raw feeds. The required columns are `fecha`, `cacao_ret_log`, `cafe_ret_log`, `brent_ret_log`, `oni_tiempo_real`, `cacao_cot_mm_neta_pct_oi`, `cafe_cot_mm_neta_pct_oi`, `cacao_precio_continuo`, and `cafe_precio_continuo`. Use a clean working directory or verify that any reused caches were produced with the same inputs and settings.
3. Run sections 1–8 for the main forecasts and results. Run sections 11–13 for the sensitivity and reviewer analyses. Confirm that no model failed or was skipped. The variance-consistent HAR-BC adds the residual variance to the forecast on the log-volatility scale, as in Equation (4). The alternative corrections are retained as sensitivity checks.
4. After sections 11–13, rerun the export cells in section 10 to refresh the forecast workbook and archive with the later results. The forecast workbook includes realized series as well as predictions; review the provider terms and remove any columns that cannot be redistributed. The tables and figures are written under `tablas/` and `figuras/`.

### Data sources and restrictions

The manuscript identifies ICE Futures U.S., the U.S. Energy Information Administration (EIA), the NOAA Climate Prediction Center, and the Commodity Futures Trading Commission (CFTC). The original ICE market data are not redistributed. No input CSV, original workbook, raw or realized market series, or cached results are included. The model-only forecast CSVs do not by themselves allow independent recalculation of the forecast losses without the corresponding authorized realized series.

### Verification status

Using the final workbook, the authors’ exported Table 4 QLIKE and RMSE values were reproduced for all nine models in both markets, to the reported precision. The rolling-window comparison and selected sensitivity results were checked against R1. The notebook was not rerun end to end.
