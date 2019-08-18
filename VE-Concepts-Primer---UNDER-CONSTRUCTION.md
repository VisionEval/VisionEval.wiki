\*** NOTE: This page will be a cliff-notes version of [Mar2019 VE Training notes](https://github.com/gregorbj/VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md) which better integrates with other existing wiki resources, and can be used in training.\***

VisionEval methods differ from traditional travel models.  This **Concepts Primer** is intended to provide a quick study for understanding VE approach. VisionEval is described as a disaggregate demand-aggregate supply model, i.e., it combines rich detail from a synthetic population with aggregate treatments of travel (multi-modal VMT and congestion without explicit trips, or transport networks).  This page is an entry-point for a basic user to understand at a high-level the main model components and overarching key concepts, to assist in developing inputs and evaluating outputs.  Further links will allow the reader to delve into further detail, as they choose.  There are several ways to present this data, but this is one way to get you started.

**Outline of VERPSM Concepts**

| Concept |  |  |  |  |
| ------ | ----------- | ----------- | ----------- | ----------- |
| **Household Synthesis & Land Use** | [Concepts](#1) | [Definitions](https://github.com/VisionEval/VisionEval/wiki/VE-Definitions---UNDER-CONSTRUCTION#definitions)| [Inputs](https://github.com/VisionEval/VisionEval/wiki/VE-Inputs-by-Concept--UNDER-CONSTRUCTION#1-inputs----household-synthesis)| [Best Practices](https://github.com/VisionEval/VisionEval/wiki/VE-Best-Practices-UNDER-CONSTRUCTION) |
| **Vehicles & Fuels** | [Concepts](#2) | Definitions | Inputs | Best Practices |
| **Congestion, freight, and emissions** | [Concepts](#3) | Definitions | Inputs | Best Practices |
| **Budgets & non-auto modes** | [Concepts](#4) | Definitions | Inputs | Best Practices |
| **Local policy actions** | [Concepts](#5) | Definitions | Inputs | Best Practices |
| **Performance Metrics ** | [Concepts](#6)| Definitions | Inputs | Best Practices |
| **Setup & Validation** | [Concepts](#7) | Definitions | Inputs | Best Practices |

[ add graphics such slide 4 & 12 of [April2019 VE Training Slides](https://github.com/VisionEval/VisionEval/wiki/VERSPM-Training/VE-RSPM_Training_Draft_Slides_3-15-19.pdf), possibly modified to better match organizational structure above?] 


Each Concept is explored below with details and links covering: 
* DEFINITIONS
* INPUTS
* HOW 
* MORE HOW 

[add over-arching methods, eg. sampling approach to identify HHs participating in varous policies, [PAYD example](https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#what-the-module-does-19)?]

# 1. Household Synthesis & Land Use
VERSPM Packages: (VESimHouseholds, VELandUse) + VEHouseholdVehicles-AssignDrivers?

## DEFINITIONS, see [More Definitions](https://github.com/VisionEval/VisionEval/wiki/VE-Definitions---UNDER-CONSTRUCTION#definitions)
  * Age groups (for persons and workers)
  * Lifecycle (aggregated NHTS definition) – used in multi-modal travel module
  * Annual income
  * Types of households: Regular & Group Quarters
  * Types of dwelling Units:  Single family, multi-family, GQ
  * Home and Work Location Types: Urban, Town, Rural
  * Bzone-level Built Form “D” variables, based on EPA Smart Location Database definitions
    * **DENSITY**
    * **DIVERSITY**
    * Destination **ACCESSIBILITY** 
    * Pedestrian-oriented network **DESIGN**
    * Urban **MIXED USE** measure. 

## INPUTS..."more Inputs (TBD)" (integrated discussion of inputs that links to current input details/units/rangelimits), [Best Practices](https://github.com/VisionEval/VisionEval/wiki/VE-Best-Practices-UNDER-CONSTRUCTION) page 
  * PUMS data (rebuild in VESimHousehold package); Oregon default data
  * Azone level forecast number of persons by 6 age groups 
    * for regular households [[azone_hh_pop_by_age.csv](https://github.com/VisionEval/VisionEval-Dev/blob/readme-dev/docs/tutorials/verspm/Modules_and_Outputs.md/#createhouseholds)]
    * for group quarters households (can be 0)[[azone_gq_pop_by_age.csv](https://github.com/VisionEval/VisionEval-Dev/blob/readme-dev/docs/tutorials/verspm/Modules_and_Outputs.md/#createhouseholds)]
  * Optional constraints on regular households (else assume PUMS value?) [filename]
    * Azone level forecast of average household size for regular households 
    * Azone level forecast of proportion of regular households that are single-person households 
  * BZone level forecast emp….[filename]
  * (Optional) constraints on employment [azone_relative_employment.csv]
    * employment rate by age and Azone relative to the employment rate for the model 
  * Azone-level forecast of average per capita income for regular & non-institutional group quarters households [filename]
  * numbers of single-family dwelling units, multifamily dwelling units, and group quarters units by Bzone and model run year.[ bzone_dwelling_units.csv]
  * distribution of households by Azone income quartile by Bzone and model run year.[ bzone_hh_inc_qrtl_prop.csv]
  * bzone_employment.csv file identifies the number of total jobs, retail jobs, and service jobs by Bzone and model run year.
  * bzone_lat_lon.csv file lists the latitudes and longitudes of the centroids of each Bzone.
  * bzone_urban-town_du_proportions.csv file lists the proportions for single-family, multifamily, and group quarters dwelling units in each Bzone in each model run year that are in Urban locations, and the proportions that are in Townlocations.
  * bzone_unprotected_area.csv file lists the Urban area, Town area, and Rural area in each Bzone that is developable by model run year. Land that is developable excludes large water bodies and areas that are protected from being developed (e.g. park land).
  * bzone_network_design.csv file tabulates pedestrian-oriented intersections per square mile by Bzone and model run year. Pedestrian-oriented intersections are intersections having four or more legs of low-speed roads (<= 30 MPH) which permit pedestrian travel and other pedestrian paths.
  * bzone_urban-mixed-use_prop.csv file allows users to establish targets for the proportion of households in each Bzone that are located in urban mixed use neighborhoods. If the value NA is entered, the model will calculate the proportion (see below).

## HOW ... more how (eg [CreateHouseholds--existing tutorials](https://github.com/gregorbj/VisionEval/blob/master/sources/modules/VESimHouseholds/inst/module_docs/CreateHouseholds.md) or [B. Gregor Apr2019 Training notes](https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#31-createhouseholds-module)
VisionEval takes statewide population inputs, assembles them into households with demographic attributes, and allocates them to input BZone-level dwelling units. Separately BZones are attributed with employment and land use attributes (location type, built form ‘D’ values, mixed use, .  Household members are identified as workers and drivers and number of household vehicles are estimated. Each home and work location is tied to a specific BZone and its associated attributes.

[move this to Policy topic?]Policies are added that apply to each bzone and thus home and work location (e.g, parking restrictions and price, demand management programs, availability of car sharing services. 

**Synthesize Households**

_Create Households_ (PUMS-identified types of households are expanded to meet user inputs)  Census PUMS (public use micro-sample) data provide probabilities that a person in one of the 6 age groups would be found in each of hundreds of household types.
   * Regular households: the module uses a iterative matrix balancing process to allocate persons by age to each of the PUMS household types matching input totals and optional constraints. 
   * Non-institutional group quarters households are simulated as single-person households

_Predict Workers_ Predict the number of workers by age group in each simulated household using Census PUMS probabilities

_Predict Income_ Predict the income for each simulated household given the number of workers in each age group and the average per capita income for the Azone where the household resides.
   * Household income models are estimated for regular households and for group quarters households using PUMS data.  Linear regression models based on district-level (AZone) per capita income, number of workers by age, and interactions between age (all and seniors) and income. 

**Land Use** (assign households to Bzone residence locations and workers to Bzone job locations)

_Predict Housing_ This module assigns a housing type, to regular households based on the respective supplies of SF and MF dwelling units in the Azone where the household resides. Binomial logit model using PUMS data based on household’s oldest age person, logged income ratio, household size, interaction of logged income ratio and household size.

Assigns each household to a Bzone based on:
   * Regular households: supply of housing units by type in each Bzone and the relative costliness of housing (see below).
   * Group quarters households: supply of group quarters units by Bzone.

_Locate Employment_ Places employment in Bzones based on input assumptions of employment by type and Bzone. Employment numbers adjusted to balance with user input on regional worker totals. 

Assigns household workers to Bzone employment locations as a function of the number of jobs in each Bzone and the inverse of distance (crow-flies, centroid lat-lon distance) between residence and employment Bzones. IPF with job total marginal and distance seed matrix.

_Assign Location Types_ Assigns households to location types: Urban, Town, Rural. Random assignment based on the household’s housing type and input proportions on the mix of dwelling unit types in each Location type of the Bzone.

_Calculate 4D Measures_ Calculates several 4D measures by Bzone. 
   * Density, Diversity, & Accessibility are calculated based on BZone population, employment, and housing datasets and developable area inputs. 
   * Design is an input

_Calculate Urban Mixed Use Measure_ - calculate land use attributes that are used in other modules. Calculates an urban mixed-use measure for the household, based on population density of the home Bzone and housing type. A binary logit model is used based on 2001 NHTS (VE2001NHTS package, w/SLD?). a binary search algorithm iterates to match an optional targeted household share in mixed use areas.

_Locate Employment_ Predict the number of workers by age group in each simulated household



# 2. Vehicles & Fuels 
(VEHouseholdVehicles, VEPowerTrainsAndFuels, VETravelPerformance-Opcosts&Fee2coverRdcosts)+workers get auto own vs. car svc & own adjustment. AssignDrivers?, veh type, age, costs (own, op)
* DEFINITIONS
* INPUTS
* HOW 
[Add conceptual discussion of input options(see [VE Training Slides](https://github.com/VisionEval/VisionEval/wiki/VERSPM-Training/VE-RSPM_Training_Draft_Slides_3-15-19.pdf), slide 32): major vehicle groups (LDV-HH, LDV-CarSvc, transit, etc. per column in slide table), veh powertrains , fuels and biofuels (rows in slide table).  
Also 3 ways to input fuels -- defaults, composite fuel CI, explicit fuel mix and biofuel shares.
Non-LDV-HH groups veh modeled in simpler way (on-road "stock" veh mix in 5 yr increments vs. LDV-HH veh built from sales mix and HH attributes, eg. age, income).  LDV-HHs sales mix is buried in package, so not easily changed, alt packages provided over time.]


# 3. Congestion, freight, and emissions  
(VETravelPerformance, VETravelPerformance-emissions/socCosts, Com+PtranEnergy&Emissions; VETransportSupply) ComSvc,HvyTrk, congestion adj to FC split, ITS/Rd performance, fuel economy adj, emissions

[These are grouped because HH VMT is added to VMT generated by other vehicles (ComSvc, HD Trucks) so total VMT can be compared to capacity (Fwy & Art Lane miles)]  
* DEFINITIONS 
* INPUTS
* HOW 
Add conceptual discussion of congestion model & associated figure ([VE Training Slides](https://github.com/VisionEval/VisionEval/wiki/VERSPM-Training/VE-RSPM_Training_Draft_Slides_3-15-19.pdf), slide 33)
How non-HH vehicles are added to enable congestion model (need full VMT vs. lane-miles capacity). Added in simpler way (on-road "stock" veh mix in 5 yr increments vs. LDV-HH veh built from sales mix and HH attributes, eg. age, income) 
Capacity is adjusted by Fwy-Art ITS policies (other than speed smoothing). Congestion model iterates to balance generalized cost btwn Fwy & Arterials (initial plit is provide in set-up inputs, HH able to move more than other vehicles). Speeds used to adjust MPG (varies by powertrain).  MPG are further adjusted by efficiency measures -- ecodrive & speed-smoothing. 
* MORE HOW 

# 4. Budgets & non-auto modes 
(VEHouseholdTravel, VETravelPerformance-budget), HH VMT estim+trips, alt mode trips/diversion, TDM/IMP methods? 
* DEFINITIONS
* INPUTS
Outline all possible pricing policies in one place...
* HOW 
How various pricing policies impact HH VMT & CarSvc. How alt mode trips/trip lengths are generated.  Adjustment for TDM/IMP.
* MORE HOW 

# 5. Local policy actions  -- are these describing modules not yet discussed, or repeated from above?
(various), MArea attributes (VETransportSupply), rds, transit,res pkg restrictions, TDM/IMP, CarSvc?,   ITS & Fuel economy/ecodrive adj?

* DEFINITIONS
* INPUTS
Something like slide 38 of [VE Training Slides](https://github.com/VisionEval/VisionEval/wiki/VERSPM-Training/VE-RSPM_Training_Draft_Slides_3-15-19.pdf) which categories the various output. And [inputs by geo](https://github.com/VisionEval/VisionEval/wiki/VERSPM-Training/VE-State_Inputs_by_Geo.pdf)

* HOW 
My idea here is to describe all policy action inputs in one place.  Perhaps this is a separate page that organizes the inputs much like [filesummary XLS](https://github.com/VisionEval/VisionEval/wiki/VERSPM-Training/VE-RSPM_File_Summary_20190226.xlsx) or [inputs by geo](https://github.com/VisionEval/VisionEval/wiki/VERSPM-Training/VE-State_Inputs_by_Geo.pdf), that then further links to input details? 
* MORE HOW 

# 6. Performance Metrics 
* DEFINITIONS [ does this apply here?]
* INPUTS [ does this apply here?] examples follow...
  * Mobility
    * Daily VMT per capita
    * Annual walk trips per capita
    * Daily Bike trips per capita
  * Economy
    * Annual all vehicle delay per capita (hours)
    * Daily household parking costs
    * Annual HH vehicle operating cost (fuel, taxes, parking)
    * Annual HH ownerhsip costs (depreciation, vehicle maintenance, tires, finance charge, insurance, registration)
  * Land Use
    * Residents liming in mixed use areas
    * Housing type (SF: MF)
  * Environmental
    * Annual GHG emissions per capita
    * HH vehicle GHG/mile
    * Commercial vehicle GHG/mile
    * Transit Vehicle GHG/mile
  * Energy
    * Annual all vehicle fuel consuption per capita (gallons)
    * Average all vehicle fuel efficiency (net miles per gallon)
    * Annual external social costs per households (total/% paid)

Specific list of metrics under each category above could correspond to standard CSV/GUI outputs we are working on.
ODOT outputs use classification above, like in [RV Strategic Assessment Report](https://www.rvmpo.org/images/studies/2015-strategic-assessment/Strategic_Asessment_Final_Report.pdf)  (Table 2 basic scenarios & appendix Table 3C for selected unidimensional multiruns).  
* HOW 

Add a matrix that maps the outputs to the "influencing variables", so people know what levers to get that outcome, and diagnostics can figure out why expected output did not occur. I've created such a [cheat sheet](https://github.com/VisionEval/VisionEval/wiki/documents/RSPM-TFLmodelVariables_May2017.pdf) for PSU multi-modal model equations (input variables for each equation), but is still too detailed (eg. equations for urban & non-urban and trips & trip length), or maybe keep detailed version for elsewhere, and less detailed version for here.  There is also the Q of how to represent secondary effects,eg. income impacts auto-ownership, which indirectly impacts bike usage. Alternatively could just discuss each topic and influencing factors in text.  

# 7. Setup & Validation 
(VETravelPerformance/LoadDefaultRoadDmtValues)
* DEFINITIONS
* INPUTS
Something like slide 16 of [VE Training Slides](https://github.com/VisionEval/VisionEval/wiki/VERSPM-Training/VE-RSPM_Training_Draft_Slides_3-15-19.pdf). 
This is confusing as there are multiple options, eg. use defaults by just specifying an area, input on own. VE-State differs from VE-RSPM.  Training notes do a good job of identifying the options.
* HOW 
Hwy Statistics defaults, self validation -- should be double checked, output VMT matches local HPMS data.
Other validation discussion: [Training notes](https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#10-calibration-and-validation)
* MORE HOW 