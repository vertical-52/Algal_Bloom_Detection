# *Algae Detection Pipeline*

## **Overview**

### **Introduction**
This project implements an automated pipeline for detecting and monitoring **algal blooms in the Baltic Sea** using **Sentinel-3 OLCI satellite data**. Algal blooms are a critical environmental issue that can harm marine ecosystems, fisheries, and water quality. Reliable and timely detection helps in ecological monitoring, research, and decision-making.

### **Purpose**
The primary goal is to provide a **scalable and reproducible method** for:
- Identifying algal bloom presence and intensity.
- Tracking seasonal and inter-annual variations.
- Supporting environmental agencies and research initiatives.

### **Approach**
The pipeline uses Sentinel-3 OLCI Level-2 data and integrates **spectral indices** with chlorophyll products for bloom detection:
- **NDCI** (Normalized Difference Chlorophyll Index)
- **CI** (Maximum Chlorophyll Index)
- **CHL_OC4ME** and 
- **CHL_NN** (chlorophyll concentrations)

These indicators are analyzed to detect bloom-prone areas and classify them into severity levels (low, moderate, high). Results are aggregated into spatial maps and temporal summaries for long-term analysis.

### **Why Sentinel-3 OLCI?**
Sentinel-3 OLCI offers **high spectral resolution in water-relevant wavelengths**, making it ideal for algal bloom monitoring in large water bodies. Its consistent coverage supports operational monitoring of the **Baltic Sea** and similar regions.

---

## **Features**

### **Core Capabilities**
- **Automated Data Handling**  
  Processes Sentinel-3 OLCI datasets in bulk, organizing outputs by year and date.
  
- **Index Computation & Filtering**  
  Calculates NDCI, CI, and chlorophyll-based products, then applies threshold-based masking.
  
- **Severity Classification**  
  Generates severity maps using weighted integration of multiple indicators.
  
- **Noise Reduction**  
  Improves accuracy with Gaussian smoothing and morphological operations.

- **Multiple Output Formats**
    - **PNG**: Severity maps for visualization
    - **GeoTIFF**: Georeferenced rasters for GIS
    - **Shapefiles**: Polygonized bloom zones
    - **Excel Reports**: Area statistics
    - **Interactive HTML Maps**: Folium overlays
    - **GIF Timelapse**: Seasonal progression animations

- **Trend Analysis**
    - Generates time-series and multi-year comparison plots.
    - Summarizes bloom dynamics by severity level.

### **Flexibility**
- Fully customizable **thresholds**, **indicator weights**, and **severity breakpoints**.
- Easily adaptable for other regions or sensors (e.g., Sentinel-2 MSI for lakes).

### **Limitations**

- **Impact of Cloud Cover**  
  The primary limitation of this workflow is **cloud presence in satellite scenes**.  
  - Clouds can obscure significant portions of the water surface, reducing data completeness and the reliability of scene-wide statistics.  
  - However, **cloud-contaminated scenes are not entirely unusable**. If the region of interest remains cloud-free, they can still provide valid bloom detection results for localized areas.  
  - For large-scale or time-series analyses, partial cloud coverage may introduce statistical bias. In most cases, this bias can be mitigated through temporal aggregation or by prioritizing scenes with minimal cloud cover.

- **Regional Threshold Adaptation**  
  The current threshold configuration is optimized for **Baltic Sea conditions**, where optical properties and chlorophyll ranges are relatively well-studied.  
  - Applying this workflow to **different regions** (e.g., lakes, tropical waters, or coastal zones) may require **adjusting thresholds and weights** to account for regional water color characteristics, turbidity, and atmospheric conditions.  
  - Calibration can be achieved through historical data analysis or validation against in-situ chlorophyll measurements.

---

## **Data Description**

The pipeline is designed and validated using **Sentinel-3 OLCI Level-2 water products** provided by the Copernicus program. These datasets offer spectral reflectance and derived biogeophysical parameters optimized for ocean and coastal monitoring.

### **Geographical and Temporal Scope**
- **Region:** Western part of the Baltic Sea  
- **Period:** 2016–2025  
- **Seasonal Coverage:** May to September (bloom-prone period)

### **Data Selection Criteria**
- Only **cloud-free scenes** or scenes with **cloud cover ≤ 10%** were used for analysis to ensure reliable detection and accurate spatial statistics.

### **Data Characteristics**
- **Sensor:** Sentinel-3 OLCI (Ocean and Land Colour Instrument)
- **Spatial Resolution:** 300 m (Full Resolution Level-2 products)
- **Spectral Bands Used:**  
    - **B06 (620 nm)**  
    - **B08 (665 nm)**  
    - **B09 (681 nm)**  
    - **B10 (709 nm)**  
- **Chlorophyll Products:**  
    - **CHL_OC4ME** (Ocean Color Algorithm)  
    - **CHL_NN** (Neural Network Chlorophyll)  

These datasets provide the necessary spectral information to calculate algae-related indices (**NDCI**, **CI**) and integrate them with chlorophyll products for robust bloom detection.

---

## Repository Structure

```text
.
├── Algen_Project           # Main project directory
│   ├── input_folder            # Raw Sentinel-3 OLCI input data
│   │   ├── Ostsee                  # Baltic Sea data (2016–2025)
│   │   │   ├── 2016                    # Data for year
│   │   │   ├── 2017
│   │   │   ├── 2018
│   │   │   ├── 2019
│   │   │   ├── 2020
│   │   │   ├── 2021
│   │   │   ├── 2022
│   │   │   ├── 2023
│   │   │   ├── 2024
│   │   │   └── 2025
│   ├── notebooks               # Jupyter notebooks for algae detection pipeline
│   │   ├── sent3_severity.ipynb    # Main notebook implementing severity detection
│   │   ├── test_notebook.ipynb     # Experimental/test scripts
│   ├── output                  # Processed outputs (maps, reports, statistics)
│   │   ├── Ostsee                  # Output for Baltic Sea data
│   │   │   ├── 2016                    # Generated outputs
│   │   │   ├── 2017
│   │   │   ├── 2018
│   │   │   ├── 2019
│   │   │   ├── 2020
│   │   │   ├── 2021
│   │   │   ├── 2022
│   │   │   ├── 2023
│   │   │   ├── 2024
│   │   │   └── 2025
├── LICENSE                 # Open-source license file
├── README.md               # Main project documentation
├── .gitattributes          # Git metadata for file encoding and diff settings
├── .gitignore              # Patterns for files/folders excluded from Git tracking
```

---
## **Methodology**

This section describes the complete workflow of the **Algae Detection Pipeline**, detailing all processing steps, applied thresholds, weights, and classification logic.

---

### **1. Data Input**
- **Source:** Sentinel-3 OLCI Level-2 Water Products (OL_2_WFR or OL_2_LFR)
- **Region:** Western Baltic Sea
- **Period:** May–September, 2016–2025
- **Input Bands:**
    - **B06 (620 nm)**
    - **B08 (665 nm)**
    - **B09 (681 nm)**
    - **B10 (709 nm)**
- **Chlorophyll Products:**
    - `CHL_OC4ME` (OC4Me algorithm)
    - `CHL_NN` (Neural Network)

---

### **2. Preprocessing**
- Collect all required bands for a given scene using `collect_band_paths()`.
- Load bands into memory as **float32 arrays** with geospatial metadata.

---

### **3. Index Calculation**
Compute algae-related indices:
- **NDCI (Normalized Difference Chlorophyll Index)**  

  $$
  \text{NDCI} = \frac{\text{Rrs}_{709} - \text{Rrs}_{665}}{\text{Rrs}_{709} + \text{Rrs}_{665} + 10^{-6}}
  $$  

  Sensitive to high chlorophyll concentrations typical for blooms.

- **CI (Maximum Chlorophyll Index)**  

  $$
  \text{CI} = (\text{Rrs}_{681} - \text{Rrs}_{665}) - \frac{(\text{Rrs}_{709} - \text{Rrs}_{665})(681-665)}{709-665}
  $$  

  Detects chlorophyll anomalies relative to baseline.

- **Chlorophyll products**:
    - `CHL_OC4ME`: Ocean Color Algorithm result
    - `CHL_NN`: Neural-network-based chlorophyll estimate

---

### **4. Thresholding**
Apply thresholds to isolate bloom-related pixels:

| Parameter       | Threshold |
|-----------------|-----------|
| **NDCI**        | ≥ **-0.01** |
| **CI**          | ≥ **0.0001** |
| **CHL_OC4ME**   | ≥ **0.7** |
| **CHL_NN**      | ≥ **0.42** |

Pixels not meeting these conditions are set to `NaN` or **0**.

---

### **5. Weighted Combination**
Combine filtered indicators into a composite score using **weighted sum**:

$$
\text{Combined Score} = \sum_{i} w_i \cdot S_i
$$

Where:

- \( S_i \) = normalized value of indicator (scaled to 0–1)

- Weights:
    - **NDCI**: 0.2
    - **CI**: 0.2
    - **CHL_OC4ME**: 0.3
    - **CHL_NN**: 0.3

---

### **6. Severity Classification**
Classify combined scores into **3 severity levels**:

| Severity Level | Condition                |
|---------------|--------------------------|
| **1 (Low)**   | 0.35 ≤ score < 0.40     |
| **2 (Moderate)** | 0.40 ≤ score < 0.45 |
| **3 (High)**  | score ≥ 0.45           |

All other pixels are classified as **0 (No bloom)**.

---

### **7. Morphological Filtering**
Reduce noise and refine bloom areas:
- Apply **Gaussian smoothing** (`sigma = 1`) on severity masks.
- Perform **binary closing** to fill small gaps.
- Remove small isolated regions: `min_size = 50 pixels` (configurable).

---

### **8. Output Generation**
Export results in multiple formats:
- **PNG**: Severity map (color-coded: white = none, green = low, yellow = moderate, red = high)
- **GeoTIFF**: Combined score or severity mask with georeferencing
- **Shapefile**: Polygonized bloom regions with severity attribute
- **Excel Summary**: Area per severity level (in km²)
- **HTML Map**: Interactive Folium map
- **GIF Timelapse**: Seasonal dynamics for each year

---

### **9. Temporal and Spatial Analysis**
- Compute **area statistics** for each severity class:  

  $$
  \text{Area (km²)} = \sum (\text{pixel area in projected CRS})
  $$

- Update **Excel summaries** for time-series trends.
- Generate **multi-year comparison plots** (Plotly interactive).

---

### **10. Parameter Configuration**
All thresholds, weights, and severity breakpoints are **fully configurable** through Python dictionaries:

```python
thresholds = {'NDCI': -0.01, 'CI': 0.0001, 'CHL_OC4ME': 0.7, 'CHL_NN': 0.42}
weights = {'NDCI': 0.2, 'CI': 0.2, 'CHL_OC4ME': 0.3, 'CHL_NN': 0.3}
severity_thresholds = [0.35, 0.40, 0.45]
```

---
## **Usage Instructions**

This section explains how to set up the environment, run the Jupyter notebook, and execute the batch processing function `process_all_algae_rootlevel(...)`. It also documents inputs/outputs and how to configure thresholds, weights, and band patterns.

---

### 1) Installation

> **Python 3.10+** is recommended. For macOS (including Apple Silicon), prefer `conda` to simplify `rasterio`/`GDAL` installation.

**Option A — conda (recommended)**
```bash
# create env
conda create -n algae-pipeline python=3.10 -y
conda activate algae-pipeline
```

```bash
# geospatial stack (pin to conda-forge for compatibility)
conda install -c conda-forge rasterio gdal geopandas shapely fiona affine folium -y
```
```bash
# rest via pip
pip install numpy pandas matplotlib pillow scipy scikit-image plotly
```

**Option B — pure pip (Linux)**

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install numpy pandas matplotlib pillow scipy scikit-image plotly folium affine
pip install rasterio geopandas shapely fiona  # may require system GDAL (see OS docs)
```

### 2) Data Layout

Place Sentinel-3 OLCI Level-2 water products in a structured tree (example for the Baltic Sea):

```text
Algen_Project/
├── input_folder/
│   └── Ostsee/
│       ├── 2016/
│       ├── 2017/
│       └── ...
└── output/              # will be created/filled automatically
```
Each date subfolder under a year should contain OLCI Level-2 TIFFs named consistently with the pattern you use (see `pattern_sent3` below).

```bash
pattern_sent3 = '*_L2_Water_{}_*.tiff'
```

### 3) Launch the Notebook
Open the main notebook and run cells top-to-bottom:
```bash
jupyter notebook notebooks/sent3_severity.ipynb
```

The notebook demonstrates:
- loading bands,
- computing indices,
- thresholding and severity classification,
- exporting to PNG/GeoTIFF/SHP/Excel/HTML and GIF timelapse generation.

### 4) Configure Parameters
These defaults are optimized for the western Baltic Sea (May–September):

```bash
# Bands and filename pattern
sent3_bands = ['B06', 'B08', 'B09', 'B10', 'CHL_OC4ME', 'CHL_NN']
pattern_sent3 = '*_L2_Water_{}_*.tiff'   # {} will be replaced by band name

# Thresholds for masking
thresholds_sent3 = {
    'NDCI': -0.01,
    'CI': 0.0001,
    'CHL_OC4ME': 0.7,
    'CHL_NN': 0.42
}

# Indicator weights (combined score)
weights_sent3 = {
    'NDCI': 0.2,
    'CI': 0.2,
    'CHL_OC4ME': 0.3,
    'CHL_NN': 0.3
}

# Severity breakpoints (combined score thresholds)
severity_thresholds_sent3 = [0.35, 0.40, 0.45]   # -> levels 1/2/3
```

> **Note:** For other regions/waters, you may need to tune thresholds and weights.

### 5) Batch Processing (single call)
Call `process_all_algae_rootlevel(...)` to iterate years/dates under a root folder and generate selected outputs:

```bash
process_all_algae_rootlevel(
    root_folder='/Volumes/ChaikaT7/Algen_Projekt/input_folder/Ostsee',
    thresholds=thresholds_sent3,
    weights=weights_sent3,
    severity_thresholds=severity_thresholds_sent3,
    bands=sent3_bands,
    pattern=pattern_sent3,
    kind_of_process=['shp', 'png', 'xlsx', 'tiff', 'html'],  # choose any subset/order
    min_size=25,           # remove small objects (pixels) after filtering
    overwrite=False        # skip scenes if output already exists
)
```

**What it does:**
- Scans yearly folders, detects valid date directories.
- For each date, runs the full pipeline:
  1. load bands → compute indices (NDCI, CI, CHL_OC4ME, CHL_NN),
  2. apply thresholds & weights → combined score,
  3. classify severity (levels 0–3),
  4. smooth/clean (Gaussian + morphological ops),
  5. export requested formats under `Algen_Project/output/Ostsee/<year>/...`.
- For `png`, also creates a per-year **GIF timelapse**.
- If `'html'` is requested anywhere, also produces **multi-year summary plots** in `/summary_plots`.


### 6) Inputs & Outputs
**Inputs**
- `root_folder`: path to the region root (e.g., `.../input_folder/Ostsee`)
- `bands`: list of required bands/products present as TIFFs per date (`B06, B08, B09, B10, CHL_OC4ME, CHL_NN`)
- `pattern`: glob pattern to find each band (`*_L2_Water_{band}_*.tiff` by default)
- `thresholds`, `weights`, `severity_thresholds`: detection/combination parameters
- `min_size`: minimum object size (pixels) retained after filtering
- `overwrite`: whether to recompute existing outputs

**Outputs** (created per date under an auto-named year/output folder):
- **PNG**: `algae_severity_<DDMMYYYY>.png` — color severity map (0=white, 1=green, 2=yellow, 3=red)
- **SHP**: folder with polygonized severity zones (`severity` attribute = 1/2/3)
- **GeoTIFF**: `algae_combined.tif` — combined score raster (float32)
- **XLSX**: `algae_summary.xlsx` — cumulative area per severity (km²) by date (keeps/updates rows)
- **HTML**: `algae_map.html` — Folium overlay for interactive browsing
- **GIF**: `algae_timelapse.gif` (per year, when png is generated)

**Where outputs go**
By default, mirrored under `Algen_Project/output/Ostsee/<year>/algae_outputs_<year>_<type>/...`


### 7) Minimal Quickstart
Process only **PNG** maps for a single year directory:

```bash
process_all_algae_rootlevel(
    root_folder='/path/to/Algen_Project/input_folder/Ostsee',
    thresholds=thresholds_sent3,
    weights=weights_sent3,
    severity_thresholds=severity_thresholds_sent3,
    bands=sent3_bands,
    pattern=pattern_sent3,
    kind_of_process=['png'],
    min_size=25,
    overwrite=False
)
```

### 8) Tips & Troubleshooting
- **Cloud cover**: Prefer scenes with ≤10% clouds (or ensure ROI is cloud-free) for reliable statistics.
- **CRS/areas**: Area statistics are computed in a projected CRS (reprojected if needed).
- **RasterIO errors**: On macOS, use `conda-forge` builds for `rasterio/gdal/geopandas`.
- **Performance**: If memory is limited, process fewer formats at once (e.g., only `['png']`), or reduce notebook image DPI.

---
## References

1. **Konik, M., Bradtke, K., & Stoń-Egiert, J. (2023).** *Cyanobacteria Index as a Tool for the Satellite Detection of Cyanobacteria Blooms in the Baltic Sea.* Demonstrates effective CI-based, threshold-driven detection of cyanobacteria blooms in the Baltic Sea.  
   [Link](https://www.mdpi.com/2072-4292/15/6/1601)

2. **Vaičiūtė, D., Sokolov, Y., Bučas, M., Dabulevičienė, T., & Zotova, O. (2024).** *EO-Based Cyanobacterial Bloom Index Testing for Ecological Status Assessment in the Baltic and Black Seas.* Uses CyaBI and thresholding with Sentinel-3 OLCI for ecological status evaluation.  
   [Link](https://www.mdpi.com/2072-4292/16/4/696)

3. **Janatian, N., et al. (2025).** *A Review on Remote-Sensing-Based Harmful Cyanobacterial Bloom Monitoring.* Summarizes CI, NDCI, MCI and threshold selection methods for bloom detection.  
   [Link](https://www.sciencedirect.com/science/article/pii/S2352938525000412)


---
## License

This project is licensed under the MIT License – see the [LICENSE](LICENSE) file for details.

---
## Citation

```bibtex
@misc{algae2025ndci,
  author       = {Anton Chaika},
  title        = {Algae Detection Using CI and NDCI Indices},
  year         = {2025},
  publisher    = {GitHub},
  note         = {Remote sensing-based detection of algae in Baltic Sea},
  howpublished = {\url{https://github.com/antonchajjka/Algen_Projekt}}
}
```

---
## Contact

For questions, feedback, or collaboration opportunities, please reach out via:

- GitHub: [antonchajjka](https://github.com/antonchajjka)
- Email: antonchajjka@gmail.com