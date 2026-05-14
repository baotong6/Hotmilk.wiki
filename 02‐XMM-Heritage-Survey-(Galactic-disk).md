# Data Guide

This page outlines the data structure, processing pipelines, and catalog locations for our XMM Galactic Disk project.

---

## 1. Data Path & Structure

All raw and processed data are stored in the shared partition. **Do not copy large datasets to your home directory.**

- **Root Directory:** `/data/galaxy/xmm/GalDisc/`

- **Raw Data (ODF):** `/data/galaxy/xmm/GalDisc/{obsid}/`

- **Processed Products (PPS):** `/data/galaxy/xmm/GalDisc/{obsid}_PPS/`
  - *Includes: Cleaned event files, images, and exposure maps.*

- **Mosaic images: **`/data/galaxy/xmm/GalDisc/mosaic_latest/`

---

## 2. Catalogs & Multi-wavelength

Before running new cross-matches, check the existing master catalogs:

- **X-ray Master Catalog:** 

`/data/tong/xmm/DR14cat/`

Read [[4XMM DR14s](https://heasarc.gsfc.nasa.gov/W3Browse/xmm-newton/xmmstack.html)](https://heasarc.gsfc.nasa.gov/W3Browse/xmm-newton/xmmstack.html)

`/data/tong/xmm/DR14s/`

Read [[4XMM DR14](https://heasarc.gsfc.nasa.gov/w3browse/xmm-newton/xmmssc.html)](https://heasarc.gsfc.nasa.gov/w3browse/xmm-newton/xmmssc.html)

- **Gaia Catalog:** 

`/data/tong/gaiasrc/`

- **Meerkat Catalog:** 

- **Parameter Lookup:** 
  - Source properties (flux, hardness ratios, variability) can be found in the columns of the master catalog.
  - Metadata for each observation (ObsID, pointing, filter) is in `obs_summary.csv`.

---

## 3. Level-3 data

Spectra, light curve, cleaned source event processed by Tong

- **Cleaned and barycentric corrected event files for each observation :** 

`/data/tong/xmm/PNEVT` and `/data/tong/xmm/MOSEVT`

- **X-ray spectra for sources in DR14 catalog:** 

`/data/tong/xmm/DR14_allspec`

- **X-ray spectra for sources in DR14s catalog:** 

`/data/tong/xmm/allspec`

- **X-ray spectra for sources in DR14s catalog:** 

## 4. Analysis Code & Pipelines

We use a standardized pipeline to ensure consistency across the survey.

- **Pipeline Repository:** `https://github.com/baotong6/xmmspec`
- **Key Scripts:**
  - `extract_spec.py`: Automated spectral extraction for point sources.
  - `generate_img.py`: Creates RGB images and contour maps.
  - `run_xspec.sh`: Batch spectral fitting using XSPEC.
  -