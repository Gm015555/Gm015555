<h1 align="center">Ghulam Muhammad</h1>

<p align="center">
  <b>GIS &amp; Remote Sensing Expert</b> · Geospatial Machine Learning · Photogrammetry
</p>

<p align="center">
  <i>I build tools that turn imagery into geography — detecting what is in a scene, and where on Earth it actually is.</i>
</p>

<p align="center">
  <a href="https://pypi.org/project/quakeion/"><img src="https://img.shields.io/pypi/v/quakeion?label=quakeion&color=1a4d6d" alt="quakeion on PyPI"></a>
  <a href="mailto:gm.angra015@gmail.com"><img src="https://img.shields.io/badge/email-contact-1a4d6d" alt="Email"></a>
  <a href="https://www.linkedin.com/in/ghulam-muhammad-0b950330b"><img src="https://img.shields.io/badge/LinkedIn-connect-1a4d6d" alt="LinkedIn"></a>
</p>

---

## About

MS Remote Sensing &amp; GIS candidate at the **Institute of Space Technology, Islamabad**, with **4+ years** of applied geospatial work on national-scale government programmes in Pakistan — cadastral mapping, municipal asset inventories, and flood disaster response.

My work spans **satellite image analysis, advanced GIS, and computer vision**. I process optical and SAR imagery for land cover classification and change detection, build spatial models for planning and disaster response, and apply deep learning to imagery that conventional GIS cannot interpret. My thesis detects roadside infrastructure in crowdsourced street-level imagery and recovers its real-world coordinates. Along the way I published **[quakeion](https://github.com/Gm015555/quakeion)**, an open-source library for earthquake–ionosphere analysis, on PyPI.

Currently looking toward doctoral research in **vision-language models for remote sensing**.

---

## Featured Work

### 🌍 [quakeion](https://github.com/Gm015555/quakeion) — earthquake–ionosphere analysis in one command

[![PyPI](https://img.shields.io/pypi/v/quakeion?color=1a4d6d)](https://pypi.org/project/quakeion/)

```python
import quakeion as qi
qi.report("japan 2025")
```

That single line finds the earthquake in the USGS catalogue, selects the nearest GNSS stations, downloads global ionosphere maps, computes ROT and ROTI at every raw epoch, flags statistical anomalies, screens geomagnetic storm days against **both** the Kp and Dst indices, and writes four publication-ready figures. Any earthquake on Earth, 1995 to today. No API keys, no accounts.

> **Why dual-index screening matters:** for one 2016 event, Kp flagged 4 disturbed days — Dst flagged 7. Anomalies on those extra days are space weather, not seismic precursors. That check is now automatic.

`pip install quakeion`

---

### 📍 Street-Level Asset Detection &amp; Geolocation *(MS thesis)*

A deep learning pipeline that detects roadside infrastructure — utility poles and similar assets — in crowdsourced **Mapillary** imagery, then recovers each object's real-world geographic coordinates through photogrammetric reasoning over camera geometry across multiple views.

**Stack:** PyTorch · OpenCV · GeoPandas · Mapillary API
**Problem:** noisy, uncontrolled mobile imagery; unknown depth; imperfect camera pose
**Output:** georeferenced asset inventory ready for utility and municipal GIS databases

*Code and results releasing alongside publication.*

---

### 🛰️ Satellite Image Analysis

Processing optical and SAR imagery for land cover classification, change detection, and environmental monitoring — from preprocessing and atmospheric correction through supervised and deep learning classification, accuracy assessment, and cartographic output. Work spanning Sentinel and Landsat archives, Google Earth Engine pipelines, and flood extent mapping for disaster response.

**Stack:** Google Earth Engine · Python (Rasterio, NumPy) · SNAP · ArcGIS Pro

---

### 🗺️ Advanced Spatial Analysis

Spatial modelling for planning and decision support: suitability and accessibility analysis, network and routing problems, interpolation and surface modelling, spatial statistics, and geodatabase design. Applied at scale to cadastral records, municipal asset inventories, and public health facility distribution.

**Stack:** ArcGIS Pro · QGIS · PostGIS · GeoPandas · ArcPy

---

### 📊 3D Global Population Density (2015–2030)

An animated 3D visualisation built from the **WorldPop 1 km grid**, where every spike's height encodes how densely people live in that cell and tinted patches mark growth since the previous epoch. Roughly 8.12 billion people rendered as terrain.

**Stack:** Python · Rasterio · NumPy · Matplotlib

---

## Toolbox

**Languages** Python · SQL

**Deep learning** PyTorch · OpenCV · object detection · CNNs · exploring vision-language models (CLIP)

**Geospatial Python** GeoPandas · Rasterio · ArcPy · Shapely · GDAL

**Satellite imagery** Google Earth Engine · Sentinel & Landsat · optical & SAR · change detection · LULC classification · GNSS/TEC

**Photogrammetry** UAV imagery · structure-from-motion · 3D reconstruction · DSM/DTM generation

**Advanced GIS** ArcGIS Pro · QGIS · PostGIS · spatial modelling · network analysis · geodatabase design · cartographic design

---

## Research Interests

Vision-language models for Earth observation · semantic understanding of geospatial scenes · street-level imagery for infrastructure mapping · ionospheric precursors to seismic events · disaster response mapping

---

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Gm015555&show_icons=true&hide_border=true&title_color=1a4d6d&icon_color=1a4d6d" alt="GitHub stats" height="150">
</p>

<p align="center">
  <sub>📍 Khushab, Punjab, Pakistan · open to research collaborations and remote geospatial work</sub>
</p>
