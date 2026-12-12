# Bluff Retreat from Ellwood to Goleta Beach: Does Development Matter?

Blog post: https://kailani-boop.github.io/iv-bluff-erosion/reports/iv_bluffs.html

## Purpose

Coastal bluffs along the UCSB coastline, from Ellwood Mesa through Isla Vista to Goleta Beach, are retreating, putting bluff-top homes, many of them student rentals, at risk. This repository contains a technical blog post that uses a gamma generalized linear model to test whether historical bluff retreat rates differ between developed and undeveloped stretches of this coastline, after accounting for wave exposure. It was completed as the final project for EDS 222: Statistics for Environmental Data Science in the UCSB Master of Environmental Data Science (MEDS) program.

## Repository Structure
```
.
├── README.md
├── _quarto.yml          # renders the blog post into docs/
├── data/                # raw data (not tracked by git; see Data access)
├── docs/                # rendered blog post, published with GitHub Pages
├── output/              # cleaned data and intermediate files
├── R/                   # R scripts with function definitions
└── reports/
    ├── iv_bluffs.qmd    # blog post source
    └── images/
        └── bluffs.jpg
```

## Data Access

This analysis uses the U.S. Geological Survey (USGS) Coastal Storm Modeling System (CoSMoS) v3.0 Phase 2 coastal cliff retreat projections for Southern California. Each feature is a coastal transect (spaced about 100 m apart) with a historical cliff retreat rate (m/year), its uncertainty, and projected retreat rates under nine sea-level-rise scenarios. This project uses the Do Not Hold the Line version of the data, cropped to the coastline between Ellwood and Goleta Beach.

The raw data files are too large for GitHub, so `data/` is listed in `.gitignore`. To reproduce the analysis:

Go to the ScienceBase data release.
Download the coastal cliff retreat projections in KMZ format.
Unzip the download into `data/` so that the following file exists: `data/CoSMoS_v3_Phase2_coastal_cliff_retreat_projections_KMZ/Southern California Cliff Retreat Projections (Do Not Hold the Line).kmz`
Render `reports/iv_bluffs-post.qmd` from the root of the repository.

## Author
Kailani Latimer, MEDS student, Bren School of Environmental Science & Management, UC Santa Barbara

## References and Acknowledgements
- Hapke, C. J., & Reid, D. (2007). *National assessment of shoreline change, part 4: Historical coastal cliff retreat along the California coast* (Open-File Report 2007-1133). U.S. Geological Survey. <http://pubs.usgs.gov/of/2007/1133/>
- Isla Vista Community Services District. (n.d.). *Cliff erosion in Isla Vista*. <https://islavistacsd.ca.gov/cliff-erosion-in-isla-vista>
- Limber, P. W., & Barnard, P. L. (2017). *CoSMoS Southern California v3.0 Phase 2 projections of coastal cliff retreat due to 21st century sea-level rise* [Data set]. U.S. Geological Survey. <https://doi.org/10.5066/F7T151Q4>
- Limber, P. W., Barnard, P. L., Vitousek, S., & Erikson, L. H. (2018). A model ensemble for projecting multidecadal coastal cliff retreat during the 21st century. *Journal of Geophysical Research: Earth Surface*, 123(7), 1566–1589. <https://doi.org/10.1029/2017JF004401>
- Pawka, S. S. (1983). Island shadows in wave directional spectra. *Journal of Geophysical Research: Oceans*, 88(C4), 2579–2591.

Thank you to Max Czapanskiy and the EDS 222 teaching team for feedback on this project.
