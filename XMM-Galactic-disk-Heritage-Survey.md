# 🌌 XMM-Newton Galactic Disk Heritage Survey: Data Guide

This page outlines the data structure, processing pipelines, and catalog locations for our XMM Galactic Disk project.

---

## 📂 1. Data Path & Structure
All raw and processed data are stored in the shared partition. **Do not copy large datasets to your home directory.**

- **Root Directory:** `/data/galdisc/XMM_Heritage/`
- **Raw Data (ODF):** `/data/galdisc/XMM_Heritage/repro/ODF/`
- **Processed Products (PPS):** `/data/galdisc/XMM_Heritage/repro/PPS/`
  - *Includes: Cleaned event files, images, and exposure maps.*
- **Individual Source Products:** `/data/galdisc/XMM_Heritage/sources/[Source_ID]/`
  - *Includes: Extracted spectra (.pha), response files (.rmf, .arf), and lightcurves.*

---

## 📜 2. Catalogs & Cross-matching
Before running new cross-matches, check the existing master catalogs:

- **Master Catalog:** `/data/galdisc/XMM_Heritage/catalogs/master_cat_v1.fits`
- **Multi-wavelength Cross-match:** `/data/galdisc/XMM_Heritage/catalogs/cross_match_GLIMPSE_GAIA.fits`
- **Parameter Lookup:** 
  - Source properties (flux, hardness ratios, variability) can be found in the columns of the master catalog.
  - Metadata for each observation (ObsID, pointing, filter) is in `obs_summary.csv`.

---

## 💻 3. Analysis Code & Pipelines
We use a standardized pipeline to ensure consistency across the survey.

- **Pipeline Repository:** `https://github.com/baotong6/xmmspec`
- **Key Scripts:**
  - `extract_spec.py`: Automated spectral extraction for point sources.
  - `generate_img.py`: Creates RGB images and contour maps.
  - `run_xspec.sh`: Batch spectral fitting using XSPEC.

### 🛠️ Environment Setup
To run the analysis code, please use the designated Conda environment:
```bash
conda activate xmm_analysis
# Ensure numpy < 2.0 is installed in this environment