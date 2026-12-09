# Hi, I'm Edmond Akello 👋

**Civil engineer · Hydrology, drainage and roads · Open-source engineering software**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Edmond%20Akello-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/edmond-akello-9647741aa)

I'm a civil engineer in Nairobi working on hydrology, hydraulics, drainage and road design. I build open-source QGIS tools that bring that work out of closed desktop packages and into reproducible, checkable workflows, validated against the industry tools engineers already trust (ArcHydro, Civil 3D) and against the design manuals they work to.

## Featured projects

<p align="center">
  <a href="https://github.com/EdmondAkello/qeht"><img src="https://raw.githubusercontent.com/EdmondAkello/qeht/main/docs/images/road_catchments.jpg" alt="QEHT: catchments and flow paths of the crossings along a road" width="23%"></a>
  <a href="https://github.com/EdmondAkello/Flood-Depth"><img src="https://raw.githubusercontent.com/EdmondAkello/Flood-Depth/main/help/figures/cover_nyando.jpg" alt="FloodDepth: flood depth of the May 2024 Nyando floods in the plugin's 3D scene" width="36%"></a>
  <a href="https://github.com/EdmondAkello/LandXML-Road-and-Terrain-GIS-Tools"><img src="https://raw.githubusercontent.com/EdmondAkello/LandXML-Road-and-Terrain-GIS-Tools/main/docs/readme/cover.jpg" alt="LandXML tools: a road on its cut and fill in the offline 3D viewer" width="36%"></a>
</p>
<p align="center">
  <a href="https://github.com/EdmondAkello/Road-Furniture-Designer"><img src="https://raw.githubusercontent.com/EdmondAkello/Road-Furniture-Designer/main/docs/user-guide/figures/fig_map_junction.png" alt="Road Furniture Designer: a junction layout on the QGIS map" width="48%"></a>
</p>
<p align="center"><sub>QEHT · FloodDepth · LandXML Road &amp; Terrain GIS Tools · Road Furniture Designer (synthetic demonstration data; the FloodDepth cover is the May 2024 Nyando floods on Sentinel-2)</sub></p>

### 🛣️ [Road Furniture Designer](https://github.com/EdmondAkello/Road-Furniture-Designer)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24162212.svg)](https://doi.org/10.5281/zenodo.24162212)

A QGIS plugin for road furniture along a Civil 3D LandXML alignment, to the Kenya Road Design Manual (2025):
- Traffic signs, markings, road studs, safety barriers, traffic calming and speed limit zones, proposed from the road geometry or placed by hand.
- Junctions, roundabouts, bus and truck bays, climbing and descending lanes, brake check areas and truck escape ramps.
- A live inventory for the QTO, an A3 report with checks against the geometry, a georeferenced DXF and 3D feature lines back to Civil 3D.

Runs on QGIS 3.44 and 4 with nothing to install, and comes with a full user guide and technical manual. Submitted to the official QGIS plugin repository.

### 🌧️ [QEHT — QGIS Engineering Hydrology Toolkit](https://github.com/EdmondAkello/qeht)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23393476.svg)](https://doi.org/10.5281/zenodo.23393476)

Terrain and road-drainage hydrology in QGIS, from a DEM and a road to a design hydrology package for every crossing:
- Fill, D8 flow direction with two flat methods, accumulation, streams, catchments, longest flow paths and the catchment characteristics a design flood needs (slopes, soils, curve number, rainfall, time of concentration by five methods, erosion).
- Road crossing candidates, a drainage coverage check, DEM uncertainty and a review register with one sign-off sheet per crossing.
- Pure NumPy and GDAL, so it runs where SAGA, GRASS and subprocesses are blocked; validated against a commercial hydrology toolset and benchmarked against TauDEM and RichDEM on 80 tiles across Kenya.

Available in the official QGIS plugin repository, with a user guide that opens offline from every tool's Help button.

### 🗺️ [LandXML Road & Terrain GIS Tools](https://github.com/EdmondAkello/LandXML-Road-and-Terrain-GIS-Tools)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23402501.svg)](https://doi.org/10.5281/zenodo.23402501)

A native QGIS Processing provider that turns Civil 3D and OpenRoads LandXML into GIS-ready data and design checks:
- TIN surfaces to GeoTIFF, plus alignments, profiles and corridor sections.
- A profile and cross-section viewer.
- Earthworks and site-grading quantities that reproduce Civil 3D's volumes.
- A geometric design review to the Kenya RDM or the AASHTO Green Book.

Co-developed with Cole Winstead; runs on QGIS 3.44 and 4. Available in the official QGIS plugin repository.

### 🌊 [FloodDepth](https://github.com/EdmondAkello/Flood-Depth)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24721636.svg)](https://doi.org/10.5281/zenodo.24721636)

Flood extent, depth and uncertainty from a satellite image and a DEM, in one run inside QGIS:
- Water from Sentinel-2, Landsat or Sentinel-1, with flood-trace mapping for floods that drained before the overpass.
- Depth from the flood edge, with a Monte Carlo ensemble for depth bands and flood probability, and an evidence layer.
- Exposure counts, lake and reservoir levels, volumes and spill points, an offline 3D scene, and exports to Google Earth and Civil 3D.

Benchmarked on Sen1Floods11; available in the official QGIS plugin repository.

## What I work on

- **Hydrology and hydraulics:** catchments, design floods, culvert and drainage design, flood mapping, erosion and scour.
- **Roads:** geometric design, drainage, road furniture and safety to the Kenya Road Design Manual, with LandXML and Civil 3D workflows.
- **Engineering software:** Python and QGIS plugins that run in-process (no installs, no pip), with tests, CI, Zenodo releases and user manuals.

## Research

Erosion and sediment risk in road drainage structures: *AJERI*, Vol. 3 No. 4, Dec 2025 (presented at AJERI's 1st Scientific Conference, Kenyatta University). Papers in progress on flow routing over flat terrain at road crossings, flood depth from satellite imagery, and lake and reservoir storage from open elevation data.

## Approach

- Engineering methods first: every tool cites the manual, standard or paper it implements.
- Validated against real project data and the reference software.
- Open source, versioned and citable, so a design can be checked and reproduced.

