# Mapping Climate and Genetic Ancestry in a Formica Hybrid Zone

**Tom Nonacs | GIS Portfolio Project | ArcGIS Pro · R · Spatial Data Visualization**

![Map of Formica genetic ancestry and temperature seasonality in the Pacific Northwest](./formica_hybrid_zone.png)

## Project Overview

My master's research in entomology at the University of California, Riverside, explored the relationship between genetic ancestry and temperature seasonality in two hybridizing ant species, *Formica pacifica* and *Formica transmontanis*, in Washington and British Columbia. This GIS project uses ArcGIS Pro to visualize the spatial patterns of genetic ancestry and climatic variation investigated in that research.

The goal was to integrate geographic, climatic, and genetic information into a single figure that communicates both spatial patterns and quantitative relationships.

## Data Sources

| Dataset | Description |
|---|---|
| Population genetic and climate dataset | Georeferenced samples and estimated genetic ancestry from my master's research; climate attributes previously extracted in R. |
| [WorldClim v2.1](https://www.worldclim.org/data/worldclim21.html) | BIO4 temperature seasonality raster, 30 arc-second resolution (~1 km), representing 1970–2000 climate normals. BIO4 is the standard deviation of monthly mean temperatures multiplied by 100. |
| International boundaries | United Nations boundary layer accessed through an online feature service. |

## GIS Workflow

1. Imported the research CSV and converted longitude and latitude into point features using **XY Table To Point**.
2. Used a **definition query** to focus on the Pacific Northwest study region.
3. Added the WorldClim temperature seasonality GeoTIFF as a raster layer.
4. Applied continuous symbology to visualize genetic ancestry and climate variation.
5. Incorporated an international boundary feature service for geographic context.
6. Created a scatterplot of temperature seasonality against genetic ancestry and fitted a linear trendline.
7. Designed a map layout integrating the raster, sampling locations, legends, scatterplot, and specimen photographs.

## Results

Temperature seasonality and genetic ancestry exhibited a strong, statistically significant relationship (p < 0.001). Samples from areas with greater temperature seasonality generally exhibited lower *F. pacifica* ancestry and higher *F. transmontanis* ancestry.

The two parental species occupy environments at opposite ends of the temperature seasonality gradient, while hybrids are predominantly found in intermediate climatic conditions, suggesting that hybrids may have climatic adaptations intermediate to those of their parental species.

The map and scatterplot provide complementary geographic and quantitative views of this pattern, illustrating how genetic ancestry tracks the climatic gradient across the Cascade Range.

## Technical Skills Demonstrated

- **Spatial data management:** CSV import, XY coordinate conversion, point feature creation, and attribute filtering.
- **Raster and vector integration:** GeoTIFF climate data, georeferenced genetic observations, and online feature services.
- **Spatial visualization:** Continuous color ramps, thematic mapping, and geographic context.
- **Quantitative visualization:** Scatterplots and linear trendlines.
- **Cartography:** Map frames, legends, scale bars, labels, and integrated figure design.
- **Software:** ArcGIS Pro for GIS visualization and layout; R for prior research data preparation.

## Data and Reproducibility

The complete ArcGIS Pro project is available as a downloadable [Project Package (.ppkx)](./Formica_Hybrid_Zone.ppkx), allowing users to open the project and explore its maps, layers, symbology, charts, and layout.

The final figure is also available in [PNG](./formica_hybrid_zone.png) and [PDF](./formica_hybrid_zone.pdf) formats.

ArcGIS Pro is required to open and modify the project. The climate datasets are publicly available through WorldClim.

## References

Fick, S. E., & Hijmans, R. J. (2017). WorldClim 2: New 1-km spatial resolution climate surfaces for global land areas. *International Journal of Climatology, 37*(12), 4302–4315. https://doi.org/10.1002/joc.5086

Climate data: [WorldClim v2.1](https://www.worldclim.org/data/worldclim21.html).

International boundary data: United Nations.
