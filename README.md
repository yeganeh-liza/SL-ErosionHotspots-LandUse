# Soil-Erosion Hotspots and Land-Use in Saarland

## Research question

**Are modeled soil-erosion hotspots associated with particular land-use classes?**

This project investigates the spatial overlap between modeled soil-erosion hotspots and mapped land-use classes in Saarland, Germany. Saarland was selected after a previous comparison identified it as having the highest modeled erosion indicator among the German states assessed.

Using the 25 m WaTEM/SEDEM raster for Germany and OpenStreetMap land-use polygons, the analysis identifies the upper decile of modeled soil-loss magnitude in Saarland and calculates what share of each mapped land-use class overlaps with the identified hotspots.

## Methodology

- Reprojected Saarland vector layers to **EPSG:25832** and clipped the raster and vector layers to the Saarland boundary.
- Checked the raster's CRS, 25 m pixel size, valid-pixel percentage, NoData value, and value range.
- Converted negative soil-loss values to positive erosion magnitudes and calculated the **90th-percentile threshold: 13.193142**.
- Classified cells at or above this erosion magnitude as hotspots (`DN = 1`). Other valid cells were coded `0`; NoData cells remained NoData.
- Polygonized the hotspot raster and intersected hotspot polygons with mapped OpenStreetMap land-use polygons.
- Calculated hotspot-intersection and total mapped land-use areas in hectares. SQL was used to calculate hotspot area as a percentage of each land-use class's total mapped area.
- Summarized the results in Excel and visualized them with a Python dot plot.

## Results

In the current summary, **vineyard** has the highest hotspot share (**33.10%**), followed by **farmland** (**15.66%**) and **orchard** (**15.30%**).

![Hotspot share by land-use class in Saarland](SL_Hotspot_LandUse_dotplot.png)

## Repository files

- `SL_Hotspot_LandUse.xlsx` — summary table
- `SL_Hotspot_LandUse_dotplot.png` — dot plot
- `SL_Hotspot_Landuse_dotplot.ipynb` — Python notebook used to create the plot

## Data sources and attribution

The WaTEM/SEDEM raster was provided by the [European Soil Data Centre (ESDAC), Joint Research Centre](https://esdac.jrc.ec.europa.eu/themes/sediment-transport-using-watemsedem). See the [ESDAC page about the 25 m data](https://esdac.jrc.ec.europa.eu/content/watem-sedem-25m).

**Scientific reference:**  
Borrelli, P., Van Oost, K., Meusburger, K., Alewell, C., Lugato, E., & Panagos, P. (2018). [A step towards a holistic assessment of soil degradation in Europe: Coupling on-site erosion with sediment transfer and carbon fluxes](https://www.sciencedirect.com/science/article/pii/S0013935117308137). *Environmental Research, 161*, 291–298.

Land-use polygons were obtained from the [Geofabrik Saarland OpenStreetMap extract](https://download.geofabrik.de/europe/germany/saarland.html). © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the Open Database License (ODbL).

The WaTEM/SEDEM source raster and georeferenced processing outputs are not included in this repository because of the dataset-specific access conditions.

## Interpretation and limitations

This is an exploratory spatial-overlap analysis. A higher percentage means that a larger share of the mapped area of a land-use class overlaps with the selected hotspots. It does **not** show that the land-use class caused erosion.

The percentile threshold is relative to valid erosion-magnitude cells in Saarland; it is not a universal erosion-severity threshold. Results also depend on the WaTEM/SEDEM model and on the completeness and geometry of mapped OpenStreetMap land-use data.

## Related project

This project builds on my previous comparison of soil-erosion indicators across German states: [Soil Erosion Indicators in Germany](https://github.com/yeganeh-liza/SoilErosionIndicators-Germany).
