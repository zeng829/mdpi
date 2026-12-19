# Reproducibility materials for event-scale typhoon RI probabilities

This package accompanies *Calibrated Event-Scale Probabilities for 24-Hour Typhoon Rapid Intensification: Reliability, Thresholds, and Stability* by Jun Liu, Weixing Zeng, Zihan Liu and Yan Liu.

Download `Atmosphere-reproducibility-v1.0.zip` from [Releases](https://github.com/zeng829/mdpi/releases/tag/v1.0), extract it, and open a terminal in the extracted directory before running the commands below.

## Run the archived-results checks

Use Python 3.9.13. Create an isolated environment and install the recorded dependencies.

```sh
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/macOS: source .venv/bin/activate
python -m pip install -r requirements.txt
python run.py verify
python run.py bootstrap
python run.py figures
```

`verify` checks SHA-256 hashes, all 21 main model/policy rows, calibration-selected thresholds and the frozen scores of 204 experiments. `bootstrap` regenerates all 56 main model intervals and eight paired intervals using 1,000 whole-storm draws with seed 42. `figures` regenerates the nine scientific figures from the supplied artifacts. CSV probabilities are read with `float_precision='round_trip'`, preserving exact threshold ties. Newly generated outputs are written to `reproduced/`.

## Refit from the processed sample table

```sh
python run.py smoke
python run.py retrain-primary
python run.py retrain-suite
```

`smoke` refits the 24 h HGB model using all recorded fitting, calibration and test samples and compares its probabilities and threshold with the archive. `retrain-primary` fits the seven primary model configurations, including the five-seed MLP ensemble. `retrain-suite` fits the multilead, definition, ablation, seed, architecture, hyperparameter and rolling-origin suite. The MLP implementation requires a CUDA GPU. The recorded environment used PyTorch 2.7.1+cu118. For that build, install `torch==2.7.1` with `--index-url https://download.pytorch.org/whl/cu118` after installing the other requirements. CPU-only PyTorch supports verify, bootstrap and smoke. Fresh fits are written under `reproduced/`. Checkpoints in those directories enable resume.

Frozen-result verification tests exact experimental data and scores. Refitting on a different GPU, numerical library or software version can change floating-point outputs. A newly fitted model must be compared to the stored reference probabilities and metrics before treating it as numerically equivalent.

## Source data and raw extraction

The archive includes the versioned IBTrACS source snapshot, target configuration, forecast index, processed 11,248-row feature table, frozen calibration/test probabilities, primary weights, experiment configurations and source-file hashes. Source providers are [NOAA/NCEI IBTrACS](https://www.ncei.noaa.gov/products/international-best-track-archive) and [Copernicus Climate Data Store](https://cds.climate.copernicus.eu/). Source products retain their providers' terms.

Raw ERA5 NetCDF fields are supplied by the source provider. Their required relative paths, file sizes and SHA-256 values are in `atmosphere_revision_20261219/full/raw_source_checksums.csv`. Time traces are in `full/environment_trace.csv`. Dynamic fields comprise u/v at 250 and 850 hPa and geopotential at 500 hPa. Humidity uses 500 and 700 hPa, with a separate SST product. Extraction and aggregation are implemented in `src/full_rebuild.py` and `ri_causal_discovery/src/ri_probability_pipeline.py`.

After providing the exact files at their relative paths, run `python run.py check-raw`. Perform extraction in a separate working copy with `python atmosphere_revision_20261219/src/full_rebuild.py`, then run the fitting commands against that rebuilt table. The delivered archive reproduces the processed-data experiments without those large raw grids. A provider's newly downloaded NetCDF may differ in encoding or revision, so the hashes distinguish exact archived-source replication from a fresh source-data reconstruction.

## Files

- `run.py` provides the portable entry point.
- `requirements.txt` pins the numerical environment used for verification.
- `MANIFEST.json` records the distributed files and their SHA-256 values.
- `atmosphere_revision_20261219/full/main` contains the primary probabilities, weights, settings and scores.
- `atmosphere_revision_20261219/full/suite` contains frozen calibration/test probabilities and configuration for all 204 experiments.
- `atmosphere_revision_20261219/full/final` contains the reference analysis outputs and confidence intervals.
- `atmosphere_revision_20261219/src` and `ri_causal_discovery/src` contain the analysis and training implementations.

The target configuration's historical `split` field documents its original target-generation context. The fitting scripts define the reported four partitions as 2000–2017 fitting, 2018–2019 MLP stopping, 2020–2022 calibration and 2023–2025 testing.
