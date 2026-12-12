## Analyzing the relationship between Southern California Harmful Algal Blooms and Sea Lion Strandings (2015–2019)


![California sea lion](https://www.marinemammalcenter.org/storage/app/uploads/public/ab9/9ae/ca9/thumb__635_500_0_0_crop.jpg)

Image Source: The Marine Mammal Center.

## Project Overview

Domoic acid is a toxin produced by harmful algae. These algae can form harmful algal blooms, which can also be associated with red tides. Domoic acid makes its way through the marine food web, as species feed off the algae, contaminating organisms that are then consumed by larger marine animals. As the toxins accumulate in prey, predators consume them, resulting in illness. Domoic acid exposure can impact the nervous system, causing seizures and abnormal behavior for sea lions, causing them to strand on beaches. Most of the time, rescue and reahbilitation is neccessary to monitor the neurological symptons the sea lion is experiencing and help them in their recovery. 

This project asks whether monthly changes in particulate domoic acid at Newport Pier are associated with changes in California sea lion strandings between 2015 and 2019. The analysis fits a Poisson model of monthly stranding counts on mean Newport Pier domoic acid and season.
 

## Repository Contents


- `_quarto.yml`: Quarto project settings
- `data/`: data files 
- `R/`: R scripts
- `reports/`: Quarto source for the analysis (`blog-post.qmd`)
- `docs/`: rendered HTML and PDF output
- `images/`: images used in the report and README

## Data Sources

1. **Pacific Marine Mammal Center:** Publicly available stranding and rehabilitation records, including date, age, sex, location, and outcome.(PMMC) 

2. **Summarized CSL strandings and pier DA:** weekly stranding counts and domoic acid concentrations at Stearns Wharf, Santa Monica Pier, Newport Pier, and Scripps Pier. (Smith et al., 2023)

## References

**Datasets**

Sea lion strandings (PMMC / Strandings data)
Smith, J., Cram, J., Berndt, M., Hoard, V., Shultz, D., & Deming, A. (2023). California sea lion stranding records from "Quantifying the linkages between California sea lion (Zalophus californianus) strandings and particulate domoic acid concentrations at piers across Southern California" (Version v1) [Data set]. Zenodo. 
https://doi.org/10.5281/zenodo.8433164

Newport Pier HAB / particulate domoic acid (Newport HAB)
CalHABMAP. (n.d.). CalHABMAP – HABs Newport Beach Pier data [Data set]. ERDDAP, CALOOS. Retrieved December 11, 2026, from https://erddap.caloos.org/erddap/tabledap/HABs-NewportBeachPier.html

Coastal upwelling (CUTI)
Jacox, M. G., Edwards, C. A., Hazen, E. L., & Bograd, S. J. (2018). Coastal upwelling revisited: Ekman, Bakun, and improved upwelling indices for the U.S. West Coast. Journal of Geophysical Research: Oceans, 123(10), 7332–7350. https://doi.org/10.1029/2018JC014187

**Background sources**

Channel Islands Marine & Wildlife Institute. (n.d.). Domoic acid. https://www.cimwi.org/domoic-acid

NOAA National Centers for Coastal Ocean Science. (2017). Defining domoic acid epileptic disease. https://coastalscience.noaa.gov/project/defining-domoic-acid-epileptic-disease/

**Image source**
The Marine Mammal Center. (2025, April 23). Achievements in ocean health. https://www.marinemammalcenter.org/news/achievements-in-ocean-health