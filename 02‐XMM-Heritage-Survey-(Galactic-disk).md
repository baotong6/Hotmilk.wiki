# 📊 XMM Galactic Disk Data Guide

This page summarizes the data structure, catalog locations, processed products, and useful analysis resources for the **XMM Galactic Disk project**.

> **❗ Important**
> All large XMM data products are stored on shared data partitions.  
> Please **do not copy large datasets to your home directory** (`/home/<username>`).

---

## 📚 Table of Contents

- [0. Data Path and Directory Structure](#0-data-path-and-directory-structure)
- [1. Catalogs and Multi-wavelength Data](#1-catalogs-and-multi-wavelength-data)
- [2. Level-3 Processed Data](#2-level-3-processed-data)
- [3. Analysis Code and Pipelines](#3-analysis-code-and-pipelines)
- [4. Notes and Best Practices](#4-notes-and-best-practices)

---

<a id="0-data-path-and-directory-structure"></a>

# 🗂️ 0. Data Path and Directory Structure

The main XMM Galactic Disk data are stored under:

```text
/data/galaxy/xmm/GalDisc/
```

## 0.1 Main Directory Layout

| Data type           | Path                                      | Description                                                  |
| ------------------- | ----------------------------------------- | ------------------------------------------------------------ |
| Root directory      | `/data/galaxy/xmm/GalDisc/`               | Main project data directory                                  |
| Raw ODF data        | `/data/galaxy/xmm/GalDisc/{obsid}/`       | Original Observation Data Files for each XMM observation     |
| PPS products        | `/data/galaxy/xmm/GalDisc/{obsid}_PPS/`   | Processed products, including event files, images, and exposure maps |
| Mosaic images       | `/data/galaxy/xmm/GalDisc/mosaic_latest/` | Latest mosaic images for the Galactic Disk field             |
| Filename parameters | `/data/galaxy/xmm/galaxyparameter`        | Parameter lookup table used for file naming and observation metadata |

> **🚨 Caution**
> The shared data directory contains large files.  
> Avoid unnecessary duplication, especially in `/home/<username>`.

---

<details>

<summary>📁 Example directory structure</summary>

A typical observation may look like:

```text
/data/galaxy/xmm/GalDisc/
├── 0123456789/
│   ├── ODF files
│   └── auxiliary observation files
├── 0123456789_PPS/
│   ├── cleaned event files
│   ├── images
│   ├── exposure maps
│   └── source products
├── mosaic_latest/
│   ├── mosaic images
│   └── exposure-corrected products
└── ...
```

</details>

---

<a id="1-catalogs-and-multi-wavelength-data"></a>

<details>
<summary><h2>🔭 1. Catalogs and Multi-wavelength Data</h2></summary>

Before running new cross-matches or generating new catalogs, please check the existing master catalogs first.

---

## 1.1 X-ray Master Catalogs

### 5XMM DR15 source catalog

```text
/data/tong/xmm/DR15cat/
```

Reference:

[5XMM DR15 catalogue](https://heasarc.gsfc.nasa.gov/w3browse/all/xmmstackob.html)

---

### 4XMM DR14 source catalog

```text
/data/tong/xmm/DR14cat/
```

Reference:

[4XMM DR14 catalogue](http://xmmssc.irap.omp.eu/Catalogue/4XMM-DR14/4XMM_DR14.html)

---

### 4XMM DR14s stacked catalog

```text
/data/tong/xmm/DR14s/
```

Reference:

[4XMM DR14s stacked catalogue](https://xmmssc.aip.de/cms/catalogues/4xmm-dr14s/)

---

## 1.2 Gaia Catalog

```text
/data/tong/gaiasrc/
```

This directory contains Gaia-based source tables used for optical counterpart matching and multi-wavelength classification.

---

## 1.3 MeerKAT Catalog and Mosaic

### MeerKAT compact source catalog

```text
/fdata/meerkat/smgps_moment0_5beam_5sigma_510599row_compact_source_catalogue.csv
```

### Filtered MeerKAT catalog in the Galactic Disk region

For the longitude range crossing `l = 0°`, approximately:

```text
350° < l < 360° or 0° < l < 10°
```

use:

```text
smgps_filtered_lon_350_10.csv
```

### MeerKAT mosaic image

```text
Meerkat_Mosaic.fits
```

> **🚨 Caution**
> The MeerKAT mosaic FITS file is approximately **8 GB**.  
> Loading the full-resolution file directly into memory may crash your session.

> **💡 Tip**
> Use chunked reading, cutouts, memory mapping, or region-based loading when working with large FITS mosaic images.

---

## 1.4 Parameter Lookup

Source properties such as fluxes, hardness ratios, variability information, and other catalog-level parameters can be found in the relevant columns of the master catalogs.

Useful catalogs include:

```text
/data/tong/xmm/DR14cat/GalDisc_4xmmdr14_flag1_best_exp.fits
```

```text
/data/tong/xmm/DR14s/GalDisc_4xmmdr14s_new_cleaned_realsrc.fits
```

---


<p align="right">
  <a href="#1-catalogs-and-multi-wavelength-data">⬆ Back to the section header / collapse button</a>
</p>

</details>

---

<a id="2-level-3-processed-data"></a>

<details>
<summary><h2>🧪 2. Level-3 Processed Data</h2></summary>

“Level-3” data refers to higher-level products processed by Tong, including cleaned event files, barycentric-corrected event files, source spectra, and photon-event files for timing analysis.

---

## 2.1 Cleaned and Barycentric-corrected Event Files

### EPIC-pn event files

```text
/data/tong/xmm/PNEVT/
```

### EPIC-MOS event files

```text
/data/tong/xmm/MOSEVT/
```

These files are useful for event-level analysis, timing work, and custom product extraction.

---

## 2.2 X-ray Spectra for DR15 Sources

Spectra for sources in the **5XMM DR15 catalog** are stored under:

```text
/data/tong/xmm/DR15_allspec/{source_dr15_id}_spec/
```

Here:

```text
{source_dr15_id}
```

is the source index in:

```text
/data/tong/xmm/DR15cat/GalDisc_DR15cat_sumflag01.fits
```


---

## 2.3 X-ray Spectra for DR14s Sources

Spectra for sources in the **4XMM DR14s stacked catalog** are stored under:

```text
/nasdata/tong/xmm/DR14s_spec/{source_dr14s_id}_spec/
```

Here:

```text
{source_dr14s_id}
```

is the source index in:

```text
/data/tong/xmm/DR14s/GalDisc_4xmmdr14s_new_cleaned_realsrc.fits
```
Spectra for sources in the **4XMM DR14 catalog** are stored under:

```text
/nasdata/tong/xmm/DR14_allspec/{source_dr14_id}_spec/
```

Here:

```text
{source_dr14_id}
```

is the source index in:

```text
/data/tong/xmm/DR14cat/GalDisc_4xmmdr14_flag1_best_exp.fits
```

---

## 2.4 Photon-event Files for Point Sources

Photon-event files for point sources, mainly used for timing analysis, are stored under:

```text
/nasdata/tong/srcevt/{obsid}/src_{detector}evt_{ra}_{dec}.fits
```

Associated text files are stored as:

```text
/nasdata/tong/srcevt/{obsid}/src_{detector}evt_{ra}_{dec}.txt
```

These event files can be used to create light curves with arbitrary time binning.

> **📝 Note**
> The `{detector}` field usually refers to EPIC detectors such as `pn`, `mos1`, or `mos2`.

---

<details>

<summary>⏱️ Example use case: create a custom light curve</summary>

A typical workflow is:

1. Locate the source photon-event file.
2. Select the desired detector.
3. Apply time filtering if needed.
4. Bin photons using the preferred time bin size.
5. Perform timing analysis, such as period search or variability testing.

Example event file pattern:

```text
/nasdata/tong/srcevt/{obsid}/src_{detector}evt_{ra}_{dec}.fits
```

You can then use your own Python, Stingray, FTOOLS, SAS, or custom timing scripts to generate light curves.

</details>

---


<p align="right">
  <a href="#2-level-3-processed-data">⬆ Back to the section header / collapse button</a>
</p>

</details>

---

<a id="3-analysis-code-and-pipelines"></a>

<details>
<summary><h2>🧰 3. Analysis Code and Pipelines</h2></summary>

This section should list the main scripts and pipelines used for the XMM Galactic Disk project.

> **📝 Note**
> Add links or paths to the most up-to-date code repositories here.

---

## 3.1 Suggested Pipeline Categories

| Pipeline type | Purpose | Status |
|---|---|---|
| Event processing | Clean and filter EPIC event files | To be added |
| Image generation | Create images and exposure maps | To be added |
| Source detection | Run or summarize source detection products | To be added |
| Spectral extraction | Extract source and background spectra | To be added |
| Timing analysis | Generate light curves and search periodicity | To be added |
| Multi-wavelength matching | Cross-match X-ray sources with Gaia, MeerKAT, etc. | To be added |
| Catalog generation | Build and update master catalogs | To be added |

---

<details>

<summary>🧩 Template for adding a pipeline</summary>

Use the following template when adding a new analysis script or pipeline.

### Pipeline Name

**Purpose:**  
Short description of what this pipeline does.

**Location:**  
`/path/to/pipeline/`

**Main script:**  
`script_name.py`

**Input:**  
`/path/to/input/files/`

**Output:**  
`/path/to/output/files/`

**Example command:**  
`python script_name.py --input input_file --output output_dir`

**Required environment:**  
For example: `conda activate xmm_env`

**Notes:**  
Add assumptions, caveats, required calibration files, or known limitations.

</details>

---


<p align="right">
  <a href="#3-analysis-code-and-pipelines">⬆ Back to the section header / collapse button</a>
</p>

</details>

---

<a id="4-notes-and-best-practices"></a>

<details>
<summary><h2>✅ 4. Notes and Best Practices</h2></summary>

## 4.1 Before Running New Analysis

Before generating new products, please check whether similar products already exist.

Recommended checks:

```bash
ls /data/tong/xmm/
```

```bash
ls /data/galaxy/xmm/GalDisc/
```

```bash
find /data/tong/xmm/ -name "*source_id_or_obsid*"
```

---

## 4.2 Avoid Duplicating Large Data

Please avoid copying large files from:

```text
/data/galaxy/xmm/GalDisc/
```

to:

```text
/home/<username>/
```

Instead, use:

```text
/data/<username>/
```

or:

```text
/fdata/<username>/
```

---

## 4.3 Recommended Working Style

- Keep original shared datasets unchanged.
- Store personal intermediate products in `/data/<username>` or `/fdata/<username>`.
- Use clear filenames that include `obsid`, source ID, detector, or catalog ID when relevant.
- Document your output products in a README file if they may be useful to others.
- Avoid overwriting shared files unless you are maintaining the official catalog or pipeline.

---

## 4.4 Quick Data-location Summary

| Product              | Location                                             |
| -------------------- | ---------------------------------------------------- |
| Raw ODF              | `/data/galaxy/xmm/GalDisc/{obsid}/`                  |
| PPS products         | `/data/galaxy/xmm/GalDisc/{obsid}_PPS/`              |
| Mosaic images        | `/data/galaxy/xmm/GalDisc/mosaic_latest/`            |
| DR14 catalog         | `/data/tong/xmm/DR14cat/`                            |
| DR14s catalog        | `/data/tong/xmm/DR14s/`                              |
| Gaia catalog         | `/data/tong/gaiasrc/`                                |
| MeerKAT catalog      | `/fdata/meerkat/`                                    |
| pn event files       | `/data/tong/xmm/PNEVT/`                              |
| MOS event files      | `/data/tong/xmm/MOSEVT/`                             |
| DR14 spectra         | `/nasdata/tong/xmm/DR14_allspec/{source_dr14_id}_spec/` |
| DR14s spectra        | `/nasdata/tong/xmm/DR14s_spec/{source_dr14s_id}_spec/`     |
| Source photon events | `/nasdata/tong/srcevt/{obsid}/`                      |

---


<p align="right">
  <a href="#4-notes-and-best-practices">⬆ Back to the section header / collapse button</a>
</p>

</details>

---

_Last updated: 2026-07-14_  
_Maintainer: Tong Bao_
