\*** NOTE: This page will be a cliff-notes version of [Mar2019 VE Training notes](https://github.com/gregorbj/VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md) which better integrates with other existing wiki resources, and can be used in training.\***

VisionEval methods differ from traditional travel models.  This **Concepts Primer** is intended to provide a quick study for understanding the basic approaches. VisionEval is described as a disaggregate demand-aggregate supply model, i.e., it combines rich detail from a synthetic population with aggregate treatments of travel (multi-modal VMT and congestion without explicit trips, or transport networks).

**Outline of VERPSM Concepts**
 * [Household Synthesis](#1), [Definitions](https://github.com/VisionEval/VisionEval/wiki/VE-Definitions---UNDER-CONSTRUCTION#definitions), Inputs, Best Practices
 * [Vehicles & Fuels](#2)
 * [Congestion, freight, and emissions](#3)
 * [Budgets & non-auto modes](#4)
 * [Local policy actions](#5)
 * [Setup & Validation](#6)

Each Concept is explored below with details and links covering: 
* DEFINITIONS
* INPUTS
* HOW 
* MORE HOW 

# 1. Household Synthesis
VERSPM Packages: (VESimHouseholds, VELandUse) + VEHouseholdVehicles-AssignDrivers?

## DEFINITIONS, see [Definitions](https://github.com/VisionEval/VisionEval/wiki/VE-Definitions---UNDER-CONSTRUCTION#definitions)
  * Age groups (for persons and workers): 0-14, 15-19, 20-29, 30-54, 55-64, 65+
  * Lifecycle (aggregated NHTS definition) – used in multi-modal travel module
    * 01: one adult, no children
    * 02: 2+ adults, no children
    * 03: one adult, children (corresponds to NHTS 03, 05, and 07)
    * 04: 2+ adults, children (corresponds to NHTS 04, 06, and 08)
    * 09: one adult, retired, no children
    * 10: 2+ adults, retired, no children
  * Annual income???
  * Types of households:
    * Regular households - related and unrelated persons living in the same dwelling unit
    * Group quarters households - persons living in non-institutional group quarters such as college dorm (household size =1)
  * Types of dwelling Units: 
    * Single-family (SF) 
    * Multifamily (MF)
    * Group Quarters (GQ)
  * Home and Work Location Types:
    * Urban - located within an urbanized area <MORE HERE...vs. "urbanized">
    * Town - located in a smaller urban area that does not have enough population to qualify as an urbanized area
    * Rural - located in an area characterized by low density dispersed development
  * Bzone-level Built Form “D” variables, based on EPA Smart Location Database definitions
    * **DENSITY**
      * Population density (EPA SLD D1B)
      * Employment density (D1C)
      * Activity density (employment + households) (D1D)
    * **DIVERSITY**
      * ratio of jobs to households (D2A_JPHH)
      * ratio of workers living in the zone to jobs located in the zone (D2A_WRKEMP).
      * entropy measure calculated from the number of jobs by sector and number of households (D2A_EPHHM)
    * Destination **ACCESSIBILITY** measure (D5), harmonic mean of jobs within 2 miles and population within 5 miles of the Bzone centroid
    * Pedestrian-oriented network **DESIGN **measures (D3bpo4), an input
    * Bzone-level Urban **MIXED USE** measure. Based on the 2001 National Household Travel Survey measure of the block group level urban/rural indicator. This measure developed by Claritas uses the density of the tract and surrounding tracts to identify the urban/rural context of the tract and identified 4 categories: urban, suburban, second city, town and rural. The urban category roughly corresponds to the inner portions of urbanized areas that are generally characterized by more urban and mixed-use development.

## INPUTS
  * PUMS data (rebuild in VESimHousehold package); Oregon default data
  * Azone level forecast number of persons by 6 age groups 
    * for regular households [filename]
    * for group quarters households (can be 0)[filename]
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

## HOW 
VisionEval takes statewide Population inputs, assembles them into households with demographic attributes, and allocates them to input BZone-level dwelling units. BZones are also assigned employment and built form ‘D’ values.  Household drivers and vehicles are estimated.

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

## MORE HOW (links to further detailed steps) like [CreateHouseholds](https://github.com/gregorbj/VisionEval/blob/master/sources/modules/VESimHouseholds/inst/module_docs/CreateHouseholds.md)

# 2. Vehicles & Fuels 
(VEHouseholdVehicles, VEPowerTrainsAndFuels, VETravelPerformance-Opcosts&Fee2coverRdcosts)+workers get auto own vs. car svc & own adjustment. AssignDrivers?, veh type, age, costs (own, op)
* DEFINITIONS
* INPUTS
* HOW 
Add conceptual discussion of input options(see [VE Training Slides](https://github.com/VisionEval/VisionEval/wiki/VERSPM-Training/VE-RSPM_Training_Draft_Slides_3-15-19.pdf), slide 32): major vehicle groups (LDV-HH, LDV-CarSvc, transit, etc. per column in slide table), veh powertrains , fuels and biofuels (rows in slide table).  
Also 3 ways to input fuels -- defaults, composite fuel CI, explicit fuel mix and biofuel shares.
Non-LDV-HH groups veh modeled in simpler way (on-road "stock" veh mix in 5 yr increments vs. LDV-HH veh built from sales mix and HH attributes, eg. age, income).  LDV-HHs sales mix is buried in package, so not easily changed, alt packages provided over time.

* MORE HOW 

# 3. Congestion, freight, and emissions  
(VETravelPerformance, VETravelPerformance-emissions/socCosts, Com+PtranEnergy&Emissions; VETransportSupply) ComSvc,HvyTrk, congestion adj to FC split, ITS/Rd performance, fuel economy adj, emissions
* DEFINITIONS 
* INPUTS
* HOW 
Add conceptual discussion of congestion model & associated figure ([VE Training Slides](https://github.com/VisionEval/VisionEval/wiki/VERSPM-Training/VE-RSPM_Training_Draft_Slides_3-15-19.pdf), slide 33)
How non-HH vehicles are added to enable congestion model (need full VMT vs. lane-miles capacity). Added in simpler way (on-road "stock" veh mix in 5 yr increments vs. LDV-HH veh built from sales mix and HH attributes, eg. age, income)  
* MORE HOW 

# 4. Budgets & non-auto modes 
(VEHouseholdTravel, VETravelPerformance-budget), HH VMT estim+trips, alt mode trips/diversion, TDM/IMP methods? 
* DEFINITIONS
* INPUTS
Outline all possible pricing policies in one place...
* HOW 
How various pricing policies impact VMT, etc.
* MORE HOW 

# 5. Local policy actions 
(various), MArea attributes (VETransportSupply), rds, transit,res pkg restrictions, TDM/IMP, CarSvc?,   ITS & Fuel economy/ecodrive adj?
* DEFINITIONS
* INPUTS
* HOW 
My idea here is to describe all policy action inputs in one place.  Perhaps this is a separate page that organizes the inputs much like [filesummary XLS](https://github.com/VisionEval/VisionEval/wiki/VERSPM-Training/VE-RSPM_File_Summary_20190226.xlsx) or [inputs by geo](https://github.com/VisionEval/VisionEval/wiki/VERSPM-Training/VE-State_Inputs_by_Geo.pdf), that then further links to input details? 
* MORE HOW 
 
# 6. Setup & Validation 
(VETravelPerformance/LoadDefaultRoadDmtValues)
* DEFINITIONS
* INPUTS
* HOW 
* MORE HOW 