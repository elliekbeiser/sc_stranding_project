# sc_stranding_project
This is my capstone project investigating marine mammal strandings

## Research Question
How have sea surface temperature (SST) anomalies influenced the frequency, seasonality, and geographic distribution of marine mammal strandings in Southern California between 2000 and 2025?

## Project Overview and Methodology
To answer this question, this project integrates two primary datasets:
1. **Marine Mammal Stranding Records (2000–2025):** Multi-year Level A stranding records from the NOAA Marine Mammal Health and Stranding Response Database are cleaned, standardized across reporting schemas (`Field ID` / `Field Number`), and combined into a single longitudinal dataset to analyze species composition, timing, and stranding locations.
2. **NOAA CoastWatch Oceanographic Data:** Gridded daily/monthly Sea Surface Temperature (SST) data from the NOAA OISST v2.1 dataset will be spatially and temporally matched to stranding coordinates and dates to evaluate whether thermal anomalies or marine heatwaves correspond with shifts in stranding frequency or geographic hotspots.


### Data Sources and Citations
#### 1. Stranding Records 
* **Citation:** National Marine Fisheries Service, U.S. Department of Commerce (2025). *Marine Mammal Health and Stranding Response Database* [Data File]. Data received from the NOAA West Coast Region Marine Mammal Stranding Network on December 3rd, 2026.
* **Acknowledgments:** Data were provided by the **West Coast Region Marine Mammal Stranding Network (WCR-MMSN)** and its participating network member and partner organizations represented in this dataset, including:
  * Aquarium of the Pacific
  * Cabrillo Marine Aquarium
  * California Academy of Sciences (CAS)
  * California Department of Fish and Wildlife (South Coast Region, Morro Bay, Office of Spill Prevention and Response)
  * California Wildlife Center
  * Catalina Island Conservancy
  * Channel Islands Cetacean Research Unit
  * Channel Islands Marine and Wildlife Institute (CIMWI)
  * Channel Islands National Park
  * Farallones Marine Sanctuary Association
  * Marine Animal Rescue
  * Marine Mammal Care Center of Los Angeles (MMCCLA)
  * Natural History Museum of Los Angeles County
  * NMFS National Marine Mammal Laboratory, Northwest Fisheries Science Center, Southwest Fisheries Science Center, and West Coast Region
  * Northcoast Marine Mammal Center
  * Ocean Animal Response and Research Alliance (OARRA)
  * Ocean Institute – Dana Point
  * Pacific Marine Mammal Center (PMMC)
  * Point Reyes Bird Observatory (PRBO) Conservation Science
  * Quinault Indian Nation
  * Santa Barbara Marine Mammal Center
  * Santa Barbara Museum of Natural History
  * Scripps Institution of Oceanography
  * SeaWorld of California
  * The Marine Mammal Center
  * UCSB Animal Resource Center
  * *(Additional first-responder reports from local lifeguards, harbor patrols, municipal animal control agencies, military bases, and U.S. Coast Guard units are preserved in the raw dataset metadata alongside original accession `Field ID` / `Field Number` identifiers.)*

* **Data Caveats:** Per WCR-MMSN terms, stranding records rely heavily on public reporting and reflect where carcasses or live animals were found (which is influenced by winds, currents, and human beach access) rather than exact mortality locations or true population-wide mortality rates.

#### 2. Oceanographic Data
* **Citation:** Huang, B., C. Liu, V. Banzon, E. Freeman, G. Graham, B. Hankins, T. Smith, and H.-M. Zhang (2021). *NOAA 0.25-degree Daily Optimum Interpolation Sea Surface Temperature (OISST), Version 2.1*. NOAA National Centers for Environmental Information. Accessed via [NOAA CoastWatch ERDDAP](https://noaa.gov).

## AI Disclosure
AI was used as a troubleshooting aid.
