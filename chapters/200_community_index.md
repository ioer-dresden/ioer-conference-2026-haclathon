---
title: Published Contributions
---

# Published Contributions (IOER Conference 2026)

*This page indexes all community contributions published in the 2026 Sustainability Transformation HaCLAthon.*

```{admonition} How to Read & Run These Chapters
:class: hint
Badges indicate the technical format of each contribution:
* **Interactive Code** chapters can be executed directly in your browser via **Jupyter4NFDI** or **Google Colab** (🚀 launch icon in the top bar). Some chapters require a free personal **ioerDATA** or **IOER Monitor** API key.
* **Workflow Tutorial** chapters provide step-by-step instructions for desktop GIS software (e.g., QGIS).
* **Data Story** chapters pair spatial analysis with interactive web-map storytelling.
```

---

## Contributions

*   **[201: Digital Landscape Traces](../notebooks/201_digital_landscape_traces.ipynb)** ![Interactive](https://img.shields.io/badge/Type-Interactive_Code-blue?style=flat-square) ![Colab](https://img.shields.io/badge/Colab-Tested-yellow?style=flat-square&logo=googlecolab&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter4NFDI-Ready-orange?style=flat-square&logo=jupyter) — *Alexander Dunkel (IOER) & Dominik Weckmüller (TU Dresden)*  
    Exploring a privacy-safe dataset of 66 million georeferenced social media posts ({cite:alp}`dunkel_replication_2025`, {cite:alp}`Dunkel2025DigitaleSpuren`) to map spatial post composition across Germany using DuckDB, Datashader, H3 hexagons, and Lonboard.
*   **[202: Automatic Delineation of Inner Zone (§ 34 BauGB) with IBTool](../md/202_settlement_delineation_ibtool.md)** ![Tutorial](https://img.shields.io/badge/Type-Workflow_Tutorial-green?style=flat-square) ![QGIS](https://img.shields.io/badge/Software-QGIS_3.x-589632?style=flat-square&logo=qgis&logoColor=white) — *Oliver Harig*  
    A hands-on tutorial for automatically deriving settlement boundaries from building footprints and street networks using the open-source QGIS plugins [IBTool](https://github.com/IB-Tool/IB-Tool-3), [Data Wizard](https://github.com/IB-Tool/data_wizard), and [Partitioning](https://github.com/IB-Tool/ibtoolpartion) ({cite:alp}`ijgi10050353`, {cite:alp}`repec:sae:envirb:v:52:y:2025:i:7:p:1735-1755`).
*   **[203: From Footprints to Building Stock Insights](../md/203_footprints_to_building_stock_insights.md)** ![Interactive](https://img.shields.io/badge/Type-Interactive_Code-blue?style=flat-square) ![ioerDATA](https://img.shields.io/badge/ioerDATA-doi%3A10.71830%2F9CBBWV-0970B9?style=flat-square) — *Markus Münzinger & Martin Behnisch (IOER)*  
    A spatial decision-support pipeline transforming 57 million 3D building footprints ({cite:alp}`muenzinger_building_metrics`) into municipal building stock metrics, RegioStaR4 typologies, Lorenz curves, and Gini concentration analyses across Germany.
*   **[204: Hidden Herons in Urban Spaces (StoryMap)](../notebooks/204_ToStoryMap_heronUrban.ipynb)** ![Story](https://img.shields.io/badge/Type-Data_Story-orange?style=flat-square) ![StoryMap](https://img.shields.io/badge/Interactive-StoryMap-70A401?style=flat-square) — *Gongmingyue Tang (IOER)*  
    An interactive scrollytelling map connecting GBIF heron occurrences with IOER Monitor surfaces and LiDAR-based urban tree models to assess urban nesting suitability.  
    👉 **Direct Showcase:** <a href="/storymap/index.html" target="_blank" rel="noopener noreferrer"><strong>Open the Interactive Heron StoryMap ↗</strong></a> *(accompanied by the reproducible Python/MapLibre workflow in Chapter 204)*.
*   **[205: Urban Green Cooling Benefits with ioerDATA](../notebooks/205_urban_green.ipynb)** ![Interactive](https://img.shields.io/badge/Type-Interactive_Code-blue?style=flat-square) ![ioerDATA](https://img.shields.io/badge/Data-ioerDATA-green?style=flat-square) ![Token](https://img.shields.io/badge/Access-ioerDATA_Token-blueviolet?style=flat-square) — *Marzan Tasnim Oyshi & Maria Nieswand (IOER)*  
    Reusing the [ioerDATA](https://data.fdz.ioer.de/) replication package [Climate Regulation in Cities](https://data.fdz.ioer.de/dataset.xhtml?persistentId=doi:10.71830/AFW3N3) via the Dataverse API to analyze cooling benefits of urban green infrastructure across 165 German cities.
*   **[206: NetZero Urban Mobility Insight](../notebooks/206a_netzero_urban_mobility_insight.ipynb)** ![Interactive](https://img.shields.io/badge/Type-Interactive_Code-blue?style=flat-square) ![Colab](https://img.shields.io/badge/Colab-Tested-yellow?style=flat-square&logo=googlecolab&logoColor=white) ![Token](https://img.shields.io/badge/Part_2-ioerDATA_Token-blueviolet?style=flat-square) — *Sujit Kumar Sikder (IOER) & Sukanto Das (ZALF)*  
    Multi-scale spatial analysis combining global World Bank urbanisation and transport-CO₂ indicators (`206a`) with local GTFS-derived public transit service frequency grids across Germany (`206b`, [doi:10.71830/ABPCUS](https://doi.org/10.71830/ABPCUS)).

## References

```{bibliography}
:style: unsrt
:filter: docname in docnames
:keyprefix: ch200-
```
