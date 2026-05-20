# Data Guide

This page outlines the data structure, processing pipelines, and catalog locations for our XMM Galactic Disk project.

---

## 1. Data Path & Structure

All raw and processed data are stored in the shared partition. **Do not copy large datasets to your home directory.**

- **Root Directory:** `/data/galaxy/xmm/GalDisc/`

- **Raw Data (ODF):** `/data/galaxy/xmm/GalDisc/{obsid}/`

- **Processed Products (PPS):** `/data/galaxy/xmm/GalDisc/{obsid}_PPS/`
  - *Includes: Cleaned event files, images, and exposure maps.*

- **Mosaic images:** `/data/galaxy/xmm/GalDisc/mosaic_latest/`

- **Parameters for filename:** `/data/galaxy/xmm/galaxyparameter`

---

## 2. Catalogs & Multi-wavelength

Before running new cross-matches, check the existing master catalogs:

- **X-ray Master Catalog:** 

`/data/tong/xmm/DR14cat/`

Read [4XMM DR14s](https://heasarc.gsfc.nasa.gov/W3Browse/xmm-newton/xmmstack.html)

`/data/tong/xmm/DR14s/`

Read [4XMM DR14](https://heasarc.gsfc.nasa.gov/w3browse/xmm-newton/xmmssc.html)

- **Gaia Catalog:** 

`/data/tong/gaiasrc/`

- **Meerkat Catalog:** 

`/fdata/meerkat/smgps_moment0_5beam_5sigma_510599row_compact_source_catalogue.csv`

or the filtered one in 350<l<10

`smgps_filtered_lon_350_10.csv`

The mosaic image of meerkat is `Meerkat_Mosaic.fits`. 

> [!CAUTION]
> It is ~8 GB size, watch out for your RAM.
> 
> *The FITS file contains full-resolution mosaic data, loading it entirely into memory without chunking may crash your session.*


- **Parameter Lookup:** 
  - Source properties (flux, hardness ratios, variability) can be found in the columns of the master catalog.
  - Metadata for each observation (ObsID, pointing, filter) is in `obs_summary.csv`.

---

## 3. “Level-3” data

Spectra, light curve, cleaned source event processed by Tong

- **Cleaned and barycentric corrected event files for each observation :** 

`/data/tong/xmm/PNEVT` and `/data/tong/xmm/MOSEVT`


- **X-ray spectra for sources in DR14 catalog:** 

`/data/tong/xmm/DR14_allspec/{source_dr14_id}_spec/`


source_dr14_id is their index in DR14 catalog (`/data/tong/xmm/DR14cat/GalDisc_4xmmdr14_flag1_best_exp.fits)


- **X-ray spectra for sources in DR14s catalog:** 

`/data/tong/xmm/allspec/{source_dr14s_id}_spec`


source_dr14s_id is their index in DR14s catalog (`/data/tong/xmm/DR14s/GalDisc_4xmmdr14s_new_cleaned_realsrc.fits`)



- **Photon-event for point sources (for timing analysis)** 
`/nasdata/tong/srcevt/{obsid}/src_{detector}evt_{ra}_{dec}.fits` 
and 

`/nasdata/tong/srcevt/{obsid}/src_{detector}evt_{ra}_{dec}.txt` 


One can create light curve using any binning applied to those photon-event.


## 4. Analysis Code & Pipelines
