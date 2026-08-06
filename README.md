# Cone Calorimeter Combustion Data

A public data repository containing cone-calorimeter measurements and oxygen-consumption time series collected under multiple external heat fluxes.

The files retain instrument-level time resolution and are intended for combustion-data processing, oxygen-consumption analysis, method development, and reproducibility studies. Raw measurements should be interpreted together with the test metadata embedded in each workbook.

## Dataset contents

| File | Structure | Main content | Storage |
|---|---|---|---|
| [`Cone raw data sample.xlsx`](Cone%20raw%20data%20sample.xlsx) | 50 worksheets; typically 19–20 columns per test | ISO 5660-1 test metadata and multichannel time series, including O₂, CO, CO₂, pressure, mass, heat-flux, and temperature signals | Git LFS; 5.18 MB |
| [`IQR-O2 Consumption.xlsx`](IQR-O2%20Consumption.xlsx) | 1 worksheet; 4,994 rows × 8 columns | O₂-consumption data organized for 25, 35, and 50 kW·m⁻², with associated minimum/maximum fields | Git LFS; 0.17 MB |
| [`O2-TimeSeries.xlsx`](O2-TimeSeries.xlsx) | 3 worksheets: `O2 Consumption-25kW`, `O2 Consumption-35kW`, and `O2 Consumption-50kW` | Wide O₂ time-series matrices grouped by incident heat flux | Large workbook; 85.7 MB |

File sizes are approximate. The workbooks preserve the original experimental organization rather than enforcing a single normalized table.

## Measurement fields in the raw example

The raw cone-calorimeter workbook contains test metadata in the first columns and time-resolved measurement channels in the remaining columns. Observed fields include:

| Field | Unit shown in source | Description |
|---|---|---|
| `time` | s | Elapsed test time |
| `O2` | % | Oxygen concentration |
| `DPT` | Pa | Differential-pressure signal |
| `CO`, `CO2` | % | Gas concentrations |
| `PDM`, `PDC` | – | Instrument correction or calibration channels retained from the export |
| `Mass` | g | Specimen mass signal |
| `Methane MFM` | slpm | Methane mass-flow signal |
| `APT` | kPa | Pressure channel |
| `HFM` | kW·m⁻² | Heat-flux measurement |
| Thermocouple channels | K | Cold-trap, stack, smoke, cone-heater, and spare temperatures |

The metadata section records items such as the standard, test date and time, imposed heat flux, and nominal duct flow. Field names and units above describe the workbook structure; users should consult the instrument protocol before assigning physical meaning to abbreviated channels.

## Downloading the data

Two workbooks are stored with [Git Large File Storage](https://git-lfs.com/). Install Git LFS before cloning so that Excel files are downloaded instead of pointer text.

```bash
git lfs install
git clone https://github.com/PolyFT/Cone-calorimeter-combustion-data.git
cd Cone-calorimeter-combustion-data
git lfs pull
```

To confirm that LFS objects were retrieved:

```bash
git lfs ls-files
file "Cone raw data sample.xlsx" "IQR-O2 Consumption.xlsx"
```

Both files should be recognized as Excel workbooks rather than ASCII text.

## Reading the workbooks

The following example lists workbook sheets without changing the source data:

```python
import pandas as pd

raw_book = pd.ExcelFile("Cone raw data sample.xlsx")
print(raw_book.sheet_names)

o2_book = pd.ExcelFile("O2-TimeSeries.xlsx")
print(o2_book.sheet_names)
```

Because `O2-TimeSeries.xlsx` is large and wide, read one heat-flux sheet at a time and select only the rows or columns required for the analysis:

```python
o2_35 = pd.read_excel(
    "O2-TimeSeries.xlsx",
    sheet_name="O2 Consumption-35kW",
    nrows=100,
)
```

For memory-constrained workflows, convert the required worksheet to a columnar or delimited format before repeated analysis.

## Data organization and interpretation

- `Cone raw data sample.xlsx` preserves the mixed metadata/time-series layout exported for individual tests.
- `O2-TimeSeries.xlsx` reorganizes O₂ measurements by heat flux in wide form.
- `IQR-O2 Consumption.xlsx` provides a compact derivative dataset for cross-flux comparison.
- The three workbooks represent different levels of organization and should not be concatenated without an explicit mapping and preprocessing protocol.

## Reproducibility notes

- Treat the raw workbook as the source record and perform cleaning or transformation on copies.
- Preserve test standard, incident heat flux, timing, calibration information, and units during preprocessing.
- Report any baseline correction, smoothing, interpolation, synchronization, truncation, or outlier rule used in analysis.
- Check missing values and unequal trace lengths before comparing tests.
- Do not infer sample identity or test conditions from worksheet order alone when explicit metadata are available.

## Citation and reuse

If these data support a publication, dataset, or software benchmark, cite this repository URL and the exact Git commit used. A formal dataset DOI and license have not yet been added; contact the maintainer before redistribution or commercial reuse.

## Maintainer

Maintained by [PolyFT](https://github.com/PolyFT). Questions about file structure or research use can be submitted through GitHub Issues.
