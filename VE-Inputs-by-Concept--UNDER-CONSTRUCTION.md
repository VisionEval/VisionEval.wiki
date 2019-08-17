This page summarizes the inputs by concept [this should include links to example input .csv files, such as this for [azone_hh_pop_by_age.csv](https://github.com/VisionEval/VisionEval/blob/master/sources/models/VERSPM/Test1/inputs/azone_hh_pop_by_age.csv)] 

A set of sample inputs for VERSPM can be found [here](https://github.com/VisionEval/VisionEval/tree/master/sources/models/VERSPM/Test1/inputs/).  Definitions can be found [here](https://github.com/VisionEval/VisionEval/wiki/VE-Definitions---UNDER-CONSTRUCTION).

**Definitions used by VisionEval, organized by the following VERPSM Concepts**
 * [Household Synthesis](#1)
 * [Vehicles & Fuels](#2)
 * [Congestion, freight, and emissions](#3)
 * [Budgets & non-auto modes](#4)
 * [Local policy actions](#5)
 * [Setup & Validation](#6)

# 1. Inputs -- Household Synthesis
[repeat intro from Concepts page]VisionEval takes statewide population inputs, assembles them into households with demographic attributes, and allocates them to input BZone-level dwelling units. Separately BZones are attributed with employment and land use attributes (location type, built form ‘D’ values, mixed use, .  Household members are identified as workers and drivers and number of household vehicles are estimated. Each home and work location is tied to a specific BZone and its associated attributes.

Table below identifies the inputs used in this concept. 

[from [filesummary.xls](https://github.com/VisionEval/VisionEval/wiki/VERSPM-Training/VE-RSPM_File_Summary_20190226.xlsx) -- what columns to keep?]
[should include links to actual csv input files eg. [azone_hh_pop_by_age.csv](https://github.com/VisionEval/VisionEval/blob/master/sources/models/VERSPM/Test1/inputs/azone_hh_pop_by_age.csv)]

| Package/Module| Concept | Input Filename | Quick description|
| ------- | --- | ------- | ---------------------|
|VESimHouseholds/CreateHouseholds.R|demog|azone_hh_pop_by_age.csv|Number of Household persons within 6 age groups by year by Azone |
|VESimHouseholds/CreateHouseholds.R|demog|azone_gq_pop_by_age.csv|Number of Non-Institutional Group Quarters persons by 6 age groups by year by Azone|
|VESimHouseholds/CreateHouseholds.R|demog|azone_hhsize_targets.csv|Average household size & share of 1-person households by year by Azone|
|VESimHouseholds/PredictIncome.R|demog|azone_per_cap_inc.csv|Annual Per Capita Income by type (HH, GQ) by Year by Azone|
|VEHouseholdVehicles/AssignDrivers.R|demog|region_hh_driver_adjust_prop.csv|(optional) Licensed share of driving age persons in 5 age groups relative to model estimation year (2001 NHTS) by year modelwide (default =1.0)|
|VESimHouseholds/PredictWorkers.R|demog |azone_relative_employment.csv|(optional) Employed share of Household workers in 5 age groups relative to model estimation yeaer (2001 NHTS) by year by Azone (default is 1.0)|
|VELandUse/PredictHousing|land use|bzone_hh_inc_qrtl_prop.csv|Share of Dwelling Units (HHs) in Per Capita Income quartiles by year by BZone|
|VELandUse /LocateEmployment|land use|bzone_employment.csv|Number of Total, Retail, and Service employment by year by Bzone|
|VELandUse/PredictHousing|land use|bzone_dwelling_units.csv|Number of Dwelling Units by type (SF, MF, GQ) by Year by Bzone|
|VELandUse/AssignLocTypes|land use|bzone_urban-town_du_proportions.csv|Share of Bzone Dwelling units (SF, MF, GQ) within urban and town location types by year  (town unlikely to be used in Oregon MPO applications of VE-RSPM)|
|VELandUse/Calculate4DMeasures|land use|bzone_network_design.csv|Design D (D3bpo4, pedestrian-oriented network measure as defined by EPA Smart Location Database) by year by Bzone|
|VELandUse/Calculate4DMeasures|land use|bzone_unprotected_area.csv|Land Area (water and large protected lands removed) by location type (Urban, Town, Rural) by year by Bzone|
|VELandUse /LocateEmployment|land use|bzone_lat_lon.csv	Bzone Centroid Latitute/Longitude by year by Bzone|
|VELandUse/CalculateUrbanMixMeasure|land use|bzone_urban-mixed-use_prop.csv|(optional) Share of HHs in Urban Mixed Use Neighborhoods by Year and Bzone [NHTS Claritas Urban Mixed Use definition]|

