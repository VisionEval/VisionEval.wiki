\*** NOTE: This page will be a cliff-notes version of [Mar2019 VE Training notes](https://github.com/gregorbj/VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md) which better integrates with other existing wiki resources, and can be used in training.\***

VisionEval methods differ from traditional travel models.  This **Concepts Primer** is intended to provide a quick study for understanding VE approach. VisionEval is described as a disaggregate demand-aggregate supply model, i.e., it combines rich detail from a synthetic population with aggregate treatments of travel (multi-modal VMT and congestion without explicit trips, or transport networks).  This page is an entry-point for a basic user to understand at a high-level the main model components and overarching key concepts, to assist in developing inputs and evaluating outputs.  Further links will allow the reader to delve into further detail, as they choose.  There are several ways to present this data, but this is one way to get you started.

|Topics of Interest |  |  | 
| ----------- | ----------- | ----------- |
| **Local policy actions** | [Concepts](#6)| Best Practices |
| **Performance Metrics** | [Concepts](#7)| Best Practices |
| **Scenarios** | [Concepts](#8)| Best Practices |

**Outline of VERSPM Concepts**

VisionEval is a strategic modeling system. It differs from traditional travel demand and microsimulation models principally in that it is applied earlier in the planning process [where less detail is needed], and it is used for different purposes. Rather than examining the performance of specific facilities [in detail] (assessing individual projects), VisionEval estimates [first order effects of] regional and small area performance metrics that reflect overarching policy goals such as emission reduction, regional VMT, or mode share. 

VisionEval is typically set up to run many scenarios that explore [a broad set of] alternative policies and investment priorities that may result from a variety of possible types [categories] of policy and project interventions, or from a range of possible future conditions (strong or weak economic growth, demographics that shift at different rates), or from uncertain deployment of new technologies such as app-based ridesharing (Transportation Network Companies or TNCs). A full application of VisionEval may examine hundreds or even thousands of permutations of inputs [recognizing the many possible futures], and the system allows planners and decision-makers to explore the resulting [relative] outcomes so they can visualize and discuss the relative impact and cross-influences [and unintended consequences] of factors represented across the scenarios. VisionEval allows planners to assess alternative assumptions about uncertain phenomena such as AV deployment, it is a very effective tool for identifying risks and opportunities, as well as for formulating effective strategic responses to new challenges for which little current data exists or for which many outcomes are possible yet none are certain [and expending resources for more detailed analysis is not yet fruitful. The resulting strategic plans can be refined with more detailed models, where fewer uncertainties need be explored].

Traditional travel models used for planning purposes are applied to estimate outcomes under a small number of alternate input scenarios that vary either land use (socioeconomic data) or characteristics of the transportation network (alignment, land configuration, tolls, etc.). In these models, the response to the changed inputs is estimated based on parameters typically derived from household surveys and other related data sources: that is, the behavior in the model is presumed to be what we see today. Even though such models are often behaviorally complex (e.g. activity-based models), the effort required to assess many alternative scenarios is often prohibitive, and because such models are built using complex estimation procedures rooted in detailed data about existing behavior, it can be technically difficult or impossible to reliably encode 

[VisionEval is one of the few models that provides vehicle detail enabling the estimation of GHG.  It also is unique in providing budget feedbacks on travel.  It's simulation of individual households enables it to assess policies that are a challenge to traditional models. It's quick runtime is in part due to the lack of a specific network, instead dealing with congestion and ITS-operaions policies in a more aggregate manner.] 

| Base Concept |  |  |  |  |
| ------ | ----------- | ----------- | ----------- | ----------- |
| **Household Synthesis & Land Use** | [Concepts](#1) | [Definitions](https://github.com/VisionEval/VisionEval/wiki/VE-Definitions---UNDER-CONSTRUCTION#definitions)| [Inputs](https://github.com/VisionEval/VisionEval/wiki/VE-Inputs-by-Concept--UNDER-CONSTRUCTION#1-inputs----household-synthesis)| [Best Practices](https://github.com/VisionEval/VisionEval/wiki/VE-Best-Practices-UNDER-CONSTRUCTION) |
| **Household Travel (all modes)** | [Concepts](#2) | Definitions | Inputs | Best Practices |
| **Vehicles, Fuels and emissions (all vehicle groups)** | [Concepts](#3) | Definitions | Inputs | Best Practices |

|Adjustments |  |  | 
| ----------- | ----------- | ----------- |
| **Congestion** | [Concepts](#4) | Definitions | Inputs | Best Practices |
| **Household Costs & Budgets** | [Concepts](#5) | Definitions | Inputs | Best Practices |

| |  |  | 
| ----------- | ----------- | ----------- |
| **Processing & Validation** | [Concepts](#9) | Best Practices |

[add graphics such slide 4 & 12 of [April2019 VE Training Slides](https://github.com/VisionEval/VisionEval/wiki/VERSPM-Training/VE-RSPM_Training_Draft_Slides_3-15-19.pdf), possibly modified to better match organizational structure above?] 


Each Concept is explored below with details and links covering: 
* DEFINITIONS
* INPUTS
* HOW 
* MORE HOW 

====TEMPLATE===
# 1. Concept 
Paragraph summary of methods by How Topic and applic (vs. traditional tools? why this is valuable/powerful and integral VE element vs. other tools) and list? of policies addressed.  How to deal with inputs in one concept that are implemented in later concepts.  Identify which concept for border topics (e.g., CarSvc auto own adj in concept #2 or #3?)
## DEFINITIONS, see [more definitions]()
  * term (summary list only)
## INPUTS, see [more inputs]() and [best practices]()
  * **Input Topic.**  paragraph.[files]
## HOW more how, [**Tutorials](),or [**TrainingNotes]()
_Module_. quick summary of steps (packages may split across concepts)
### **How Topic**
=====END of TEMPLATE===

[add over-arching methods, eg. sampling approach to identify HHs participating in varous policies, [PAYD example](https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#what-the-module-does-19)?]

# 1. Household Synthesis & Land Use

One of the strengths of VisionEval is the rich detail on individual households. This allows for household specific policies, travel behavior can respond to specific household costs and attributes, and outputs can be mined for differences by population groups.  The approach of building on a sythesized set of each household borrows from the most recent activity based travel demand models. 
 
VisionEval takes user input statewide population by [`age group`](), assembles them into households with demographic attributes ([`lifecycle`](), [`per capita income`]()) and allocates them to BZone-level [`dwelling units`]() inputs. Separately BZones are attributed with employment and land use attributes ([`location type`](), [`built form ‘D’ values`](), [`mixed use`](), [`employment by type`]()).  Household members are identified as workers and/or drivers and number of household vehicles are estimated. Each home and work location is tied to a specific Bzone with its associated attributes.

Policies are added that apply to each Bzone and thus to households via their assigned home and work location Bzone:
  * Parking restrictions (work and nonwork) 
  * [`Travel Demand Management`]() programs (home and work-based)
  * [`CarService`]() program availability 

## DEFINITIONS, see [more definitions](https://github.com/VisionEval/VisionEval/wiki/VE-Definitions---UNDER-CONSTRUCTION#definitions)
  * [`Age groups`]() (for persons and workers)
  * [`Lifecycle`]() (aggregated NHTS definition) – used in multi-modal travel module
  * Annual Household [`Per Capita Income`]()
  * [`Household Types`]() of : Regular & Non-instutional Group Quarters
  * [`Dwelling Unit Types`]():  Single family, multi-family, GQ
  * [`Location Types`]() for Home and Work: [`Metropolitan`](), Town, Rural
  * [`Built Form 'D' variables`](): Bzone-level attributes of: 
    * **DENSITY**, **DIVERSITY**, Destination **ACCESSIBILITY**, Pedestrian-oriented network **DESIGN** (input), Distance to **TRANSIT** (input) measures [based on EPA Smart Location Database definitions] 
  * Urban **[`MIXED USE`]()**. xxx [based on NHTS2001 definition]
   * [`Worker parking cash-out program`]().xxx
   * [`Car service`]():  Low and High service, including taxis, car sharing services (e.g. Car-To-Go, Zipcar), and future automated taxi services. 
   * [`Employment Types`](): Total, Retail, Service
   * [`Employment Rate`]()
   * [`Licensure Rate`]()
   * [`Travel Demand Management`]() Programs. Both home-based Individualized Marketing Programs (IMP) & Work-based Employee Commute Options (ECO) program
   * [`Short Trip diversion`]()
   * [`AZone mean income`]()
   * [`Auto ownership cost`]()
   * [`Transit service level`]()
   * [`Parking restrictions`]() & [`Parking Fees`](), including workplace [`parking cash-out-buy-back program`]()
   * [`Developable land area`]() (unprotected, removing parks and water)
   * [`Census PUMS`]() public use datasets for the local area
   * [`2001 National Household Travel Survey`]() public use datasets for the local area

## INPUTS...[more inputs](https://github.com/VisionEval/VisionEval/wiki/VE-Inputs-by-Concept--UNDER-CONSTRUCTION#1-inputs----household-synthesis)  [best practices-inputs](https://github.com/VisionEval/VisionEval/wiki/VE-Best-Practices-UNDER-CONSTRUCTION)  
  * **Pool of Available Households.** Modelwide, Census PUMS data represents actual households and representative mix of household composition and demographics for your area it is built into the code (must rebuilt VESimHousehold package for local PUMS data, Oregon data is the default, see [instructions to rebuilt packages])
 
  * **Population by Age Control Totals.** Azone-level inputs for
    (1) regular households and (2) group quarters households (can be 0) include population by [`age group`](), average per capita income.[azone_hh_pop_by_age.csv][[azone_gq_pop_by_age.csv](https://github.com/VisionEval/VisionEval-Dev/blob/readme-dev/docs/tutorials/verspm/Modules_and_Outputs.md/#createhouseholds)][azone_per_cap_inc] 

  * **Optional Household adjustments.** (Optional) constraints on regular households include average household size and proportion of single-person households, adjustments to [`licensure rate`]() for driving age persons. [azone_hhsize_targets.csv][region_hh_driver_adjust_prop.csv]

  * **BZone Employment by type.** Inputs for count of [`employment by type`]() in each model year (BZone). (Optional) constraints on aggregated [employment rate`]() for working age persons (Azone). [bzone_employment.csv][azone_relative_employment.csv]
     
  * **BZone Dwelling Units.** Bzone-level numbers of [`dwelling units by type`]() in each model year and proportions of each in each [`development type`](). Income quartiles tied to households in dwelling units help VisionEval assign households to a compatible BZone location. [bzone_dwelling_units.csv][bzone_hh_inc_qrtl_prop.csv][bzone_urban-town_du_proportions.csv] 

  * **BZone Land Use.** BZone inputs set the total [`developable land area`](), by [`development type`](), its location (centroid latitude-longitude) for spatially linking to source data, and input assumptions on the built form [`Design 'D'`]().  These inputs can change by model run year. [bzone_unprotected_area.csv][bzone_lat_lon.csv][bzone_network_design.csv] 

  * **Land Use-Household linkages.** VisionEval assigns a BZone to each household's home and to each household worker's work location, with the associated BZone attributes. The VisionEval-calculated [`urban mixed use`]() designation of the BZone can optionally be modified by input targets on the proportion of households assigned that designation in each Bzone  in this process.[bzone_urban-mixed-use_prop.csv]

## HOW ... more how, [HouseholdsTutorials](https://github.com/gregorbj/VisionEval/blob/master/sources/modules/VESimHouseholds/inst/module_docs/CreateHouseholds.md) or [HouseholdsTrainingNotes](https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#31-createhouseholds-module)

### **Synthesize Households**

_Customize PUMS Dataset_. MUST BE DONE BEFORE RUNNING A MODEL. Prepares a household dataset from [`Census PUMS`]() for the local area. The default data in the VESimHousehold package is for Oregon. PUMs data for other regions may be used instead, if when the package is built, the tabulation(?) reflects their region.

_Load NHTS2001 Dataset_. RUNS BEFORE MODEL RUN. Prepares a household dataset from [`2001 National Household Travel Survey`]() public use datasets for the local area. Used in estimating household DVMT, Vehicle trips, policies that require trip length distributions ([`Travel Demand Management`]() and [`Short trip diversion`]()), [`urban mixed use`]() classification, and vehicle age.

[_Create Households_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#31-createhouseholds-module>). PUMS-identified types of sample households are expanded to meet user control totals and other demographic inputs. Census PUMS (public use micro-sample) data provide probabilities that a person in one of the 6 age groups would be found in each of hundreds of household types.
   * [`Regular households`](): the module uses a matrix balancing process to allocate persons by age to each of the PUMS household types, in a way that matches input control totals and optional constraints. 
   * [`Non-institutional group quarters`]() households are simulated as single-person households.

[_Predict Workers_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#32-predictworkers-module>). The number of workers by [`age group`]() within each simulated household is predicted using [`Census PUMS`]() probabilities.

[_AssignLifeCyle_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#33-assignlifecycle-module>). Categorizes households into 6 [`lifecycle categories`]() given household age mix and employment status.

[_Predict Income_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#34-predictincome-module>). The annual income for each simulated household is predicted as a function of the household's worker count by age group, the average [`per capita income`]() where the household resides, and interactions between age (all and seniors) and income. The models are estimated with [`Census PUMS`]() data.   

### **Household Drivers and Autos**
[_AssignDrivers Module._](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#61-assigndrivers-module>). 
Assigns drivers by [`age group`]() to each household as a function of the numbers of persons and workers by age group, the household income, land use characteristics, and public transit availability. [`Metropolitan areas`]() are also sensitive to transit service level and [`urban mixed use`]() home location. Optional restriction on drivers by age group, can be used in calibration or to address trends such as lower millennial [`licensure rates`]()].

[_AssignVehicleOwnership Module_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#62-assignvehicleownership-module>).
Determines the number of vehicles owned or leased by each household as a function of household characteristics, land use characteristics, and transportation system characteristics. Households in [`metropolitan areas`]() are also sensitive to [`transit service level`]() and [`urban mixed use`]() home location.  First predicts no vehicle households, and then the number of vehicles owned (up to 6), if any.


### **Land Use Attributes** 

[_Calculate 4D Measures_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#44-calculate4dmeasures-module>). Several land use built form measures by Bzone are calculated:   [`Density`](), [`Diversity`](), & [`Destination`]() accessibility are calculated based on BZone population, employment, and dwelling unit datasets and [`developable land area`]() inputs. [`Design`]() is a user input.

[_Calculate Urban Mixed Use Measure_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#45-calculateurbanmixmeasure-module>). An [`urban mixed-use measure`]() for the household is calculated, based on population density of the home Bzone and [`dwelling unit type`](). The model is based on [`2001 NHTS data`](). The model iterates to match an optional input target on the share of households to locate in [`urban mixed use`]() areas.


### **Land Use-Household Linkages** 

[_Assign Location Types_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#43-assignloctypes-module>). Households are assigned to land use [`location types`](): Urban, Town, Rural. Random assignment based on the household’s [`dwelling type`]() and input proportions on the mix of dwelling types in each location type of the Bzone.

[_Predict Housing_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#41-predicthousing-module>). Land Use [`dwelling type`]()[SF, MF,GQ] are assigned to to regular and group quarter households based on the input BZone supply of dwelling units by type. Residential households also consider the relative costliness of housing within the AZone (logged ratio of the household’s income relative to the [`AZone's mean income`]()), household size, oldest age person, and the interaction of size and income ratio. 

[_Locate Employment_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#42-locateemployment-module>). The number of input jobs by Bzone and [`employment type`]() [retail, service, total] are scaled so that total jobs equals total household workers within the Marea. A worker table is developed and each worker is assigned to a work Bzone.  The assignment essentially uses a gravity-type model with tabulations of workers and jobs by Bzone (marginal controls) and distance between residence and employment Bzones (IPF seed, inverse of straight-line distances between home and all work BZone centroids).
 
### **Policy Levers** 

[_AssignParkingRestrictions._](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#46-assignparkingrestrictions-module>). Households are assigned specifric [`parking restrictions`]() and [`parking prices`]() for their residence, workplace(s), and other places they are likely to visit based on parking inputs by BZone ([`Metropolitan area`]() only). 
  * **Residential Parking Restrictions & Fees**. The number of free parking spaces available at the household's residence is set based on input value that identify the average residential parking spaces by [`dwelling unit type`]() in each Bzone. For household vehicles that can't be parked in a free space, a residential parking cost (part of [`auto ownership costs`]()) is identified given input parking rates for the home Bzone if any. Even no cost restrictions have an impact on...xxx
  * **Employer Parking & Fees**. Which workers pay for parking is set by inputs that define the proportion of workers facing parking fees in each Bzone. Whether their payment is part of a [`cash-out-buy-back program`](), is similarly set by input proportions by Bzone, and associated fees set by input parking rates for the work Bzone.
  * **Non-work Parking Fees**. The cost of parking for other activities such as shopping is estimated as the likelihood that a household would visit each Bzone and the [`parking fee`]() in that Bzone.  The likelihood is calculated with a gravity-type model, given the relative amount of activity in the Bzone (numbers of households by Bzone and the scaled retail and service job attractions by Bzone as marginals) and the proximity to each destination (inverse distance matrix from home Bzone seed matrix).  The average daily parking cost is a weighted average of the fee faced in each destination bzone and the likelihood of visiting that Bzone.

[_AssignDemandManagement Module_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#47-assigndemandmanagement-module>).  Households are assigned to [`individualized marketing programs`]()  based on input participation levels within their home Bzone. Each worker in the household can also be assigned to an [`employee commute options program`]() based on input participation levels for workers within their assigned work Bzone. A simple percentage reduction in household DVMT is applied based on the household's participation in one or more of these program (maximum of multiple program participation, to avoid double-counting). Worker reductions are only applied to that worker's work travel portion of overall household VMT, and summed if multiple workers in the household participate in such programs.

CAUTION:  The model assumes high-caliber TDM programs are in place that produce significant VMT savings. Inputs should reflect this. 

[_AssignCarSvcAvailability Module_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#48-assigncarsvcavailability-module>). [`Car service level`]() is assigned to each household based on the input car service coverage for where the household resides (Bzone). High Car Service availability can have an impact on [`auto ownership costs`]() (which affects number of autos owned by the household), and [`auto operating cost`]() (which is subject to household's budget limitation on VMT).


# 2. Household Travel (all modes) 
(VEHouseholdTravel, VETravelPerformance-budget), HH VMT estim+trips, alt mode trips/diversion, TDM/IMP methods? 
How household travel trips/trip lengths are generated.  How various pricing policies impact HH VMT & CarSvc. Adjustment for TDM/IMP and SOV diversion.

Travel of various modes by households (vehicle, transit, bike, and walk modes) is estimated as a simple function of the rich demographic and land use attributes of the household [see Concept #1]. In [`metropolitan areas`](), travel is also influenced by inputs on transport supply on a per capita basis, i.e., available [`roadway capacity`]() and [`bus-equivalent transit service`]() levels. Compared to traditional travel models that build up trip purpose and Origin-Destinations of trips tied to network, VisionEval uses simple regression equations that directly estimate trips and miles by mode (linked by average trip lengths). 

After adjusting VMT for household' budget limitations [see Concept #5], household VMT is further adjusted for household participation in TDM (home & work-based) and short trip SOV diversion, before calculating household trips for all modes. The household's bike miles are also adjusted to reflect SOV diversion input. 

## DEFINITIONS, see [more definitions]()
  * term (summary list only)
  * Transit D:  Weekday PM Peak Period visits by transit service within 0.25 miles.
  * Transit Service Modes: Transit Service is characterized by 8 modes. Demand responsive (DR), Vanpool (VP), Buses (standard motor bus MB, Rapid-Commuter RB), Rail (Monorail MG, Streetcar SR, Heavy-Light Rail HR).  
  * Transit Vehicle Types: van (modes DR, VP), bus (modes MB, RB), and rail (modes MG, SR, HR).
  * Transit Revenue miles:  In-service revenue miles, as defined by National Transit Database.  VisionEval estimates dead-heading when not in service, which are added to cover all miles when estimating emissions and congestion. 
  * Transit Bus equivalent-miles: Revenue miles are adjusted to bus-equivalent (i.e. mode MB) miles (e.g. ratio of , to better reflect the service level experienced by a transit rider (i.e., light rail attracts more riders per in-service mile than demand-responsive service)

  * Household DVMT by percentile. In addition to average day (7 days), VisionEval estimates DVMT for each 5% percentile (e.g. 5th percentile, 10th percentile, 15th percentile, etc.) as well as the 99th percentile. This is used to help identify whether an EV vehicle is feasible for this households typical travel
NOTE: This module estimates household vehicle travel regardless of where is occurs (i.e. outside the model region as well as inside the model region). The calculations of DVMT on roadways within urbanized areas, for the purpose of calculating congestion and its effects, are carried out by the CalculateRoadDvmt module in the VETravelPerformance package. Household vehicle travel includes travel using car services.

SOV diversion] qualifying SOV tours (i.e. round trip tours 20 miles or less in length). allows evaluating the potential for light-weight vehicles (e.g. bicycles, electric bikes, electric scooters) and infrastructure to support their use, in reducing SOV travel.  Bikes represent this diversion in the outputs, but could be other light-weight vehicle modes.  

  * Travel Demand Management program]() participation  - TDM/IMP

  * Household VMT - (auto and car share)

  * Value of Time 
  * For TDM, Parking, PAYD?, Car Service inputs -- see Concept #1

## INPUTS, see [more inputs]() and [best practices]()
Outline all possible pricing policies in one place...

  * **Transport Supply(metropolitan areas only).**
Inputs define roadway capacity (lane-miles of arterials and freeways) and transit service levels (annual revenue service miles for each of the 8 transit modes) for the urbanized area portion of each Marea by model run year. A separate Bzone-level input sets neighborhood transit accessibility or [`Transit D`]().  [marea_lane_miles.csv]()[marea_transit_service.csv]()[bzone_transit_service.csv]()
  * **Alt Modes.**  Use policies for transit, bike and walk modes include: transit service levels and transit accessibility ([`Transit D`]()) [per Transit Supply above]; Goals for the proportion of SOV diversion (20 miles or less round-trip); while walk is dependent upon....[azone_prop_sov_dvmt_diverted.csv] 
## HOW more how, [Tutorials](),or [TrainingNotes]()

### **Transport Supply (Metropolitan areas only)**
VEHTransportSupply\ [_Assign Transit Service_](https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#51-assigntransitservice-module)
In Metropolitan areas, transit service levels are input.  to the metropolitan area (Marea) and neighborhoods (Bzones). MArea-wide annual revenue-miles (i.e. transit miles in revenue service) by [`8 transit mode types`]() are read from inputs [best practices relies on NTD history]. A bzone-level [`Transit D`]() attribute establishes metropolitan household's access to transit (not yet work access), based on inputs on relative transit accessibility. Using factors derived from the National Transit Database (NTD), input annual [`transit revenue miles`]() of each of the [`8 transit mode`]() are converted to [`bus-equivalent-miles`]() by [`3 transit vehicle types`]() (van, bus, and rail). Computes the relative transit supply, bus-equivalent lane-miles per capita.

VEHTransportSupply\ [_Assign Road Miles_](https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#52-assignroadmiles-module). Stores input on the numbers of freeway lane-miles and arterial lane-miles by Marea and year. Computes the relative roadway supply, arterial and freeway lane-miles per capita.


### **Household Vehicle Travel**
The actions are performed in this sequence: (1) CalculateHouseholdDvmt with adj (cashout, payd, carSvc)  (2) CalculateVehicleOperatingCost (3) Adjust it to fit within BudgetHouseholdDvmt (4) ApplyDvmtReductions due to TDM/IIMP and SOV diversion. (5) 'CalculateVehicleTrips' and 'CalculateAltModeTrips'. 

VEHouseholdTravel\ [_CalculateHouseholdDvmt_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#71-calculatehouseholddvmt-module>)
Household average daily vehicle miles traveled (VMT) is estimated as a function of household characteristics(income, workers, kids, drivers), vehicle ownership, and attributes of the neighborhood (population density) and [`metropolitan area`]() ([`urban mixed-use`](), [`transit service level`](), [`road lane-miles`]()) where the household resides. It also calculates household DVMT percentiles which are used by other modules to calculate whether a household is likely to own an electric vehicle (EV) and to calculate the proportions of plug-in hybrid electric vehicles (PHEV) DVMT powered by electricity. First,  households with no DVMT on the travel day are identified. Then DVMT is estimated for those that travel. Average and DVMT quantiles are estimated to reflect day-to-day variance that helps identify whether an EV vehicle is feasible for this households typical travel. Uses NHTS2001 data (VE2001NHTS package)

VEHouseholdTravel\ [_CalculateVehicleTrips_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#73-calculatevehicletrips-module>)
This module calculates average daily vehicle trips for households consistent with the household DVMT. Average length of household vehicle trips is estimated as a function of household characteristics(drivers/non-driers, income), vehicle ownership ([`auto insufficiency`]()), and attributes of the neighborhood (population density) and [`metropolitan area`]() ([`urban mixed-use`](), [`freeway lane-miles`]()) where the household resides, and interactions among these variables.  The average trip length is divided into the average household DVMT to get an estimate of average number of daily vehicle trips. 

### **Household Travel Policy Adjustment**

VEHouseholdTravel\ [_DivertSovTravel_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#74-divertsovtravel-module>)
Household single-occupant vehicle (SOV) travel is reduced to achieve micro-transportation input policy goals, i.e., for diverting a portion of SOV travel within a 20-mile tour distance (round trip distance). This allows evaluating the potential for light-weight vehicles (e.g. bicycles, electric bikes, electric scooters) and infrastructure to support their use, in reducing SOV travel.  First, he amount of the household's DVMT that occurs in SOV tours having round trip distances of 20 miles or less is estimated. Then the average trip length within those tours is estimated. Both models are sensitive to household characteristics(drivers, income, kids), vehicle ownership ([`auto sufficiency`]()), and attributes of the neighborhood (population density, dwelling type) and [`metropolitan area`]() ([`urban mixed-use`](), [`freeway lane-miles`]()) where the household resides, and the household's overall DVMT.  Both models have multiple stages, including stochastic simulations to capture day-to-day variations.  

The diversion of these short trips is assumed to only apply in urban and town [`location types`]().  The DVMT reductions are allocated to households as a function of the household's SOV DVMT and (the inverse of) SOV trip length. In other words, it is assumed that households having more qualifying SOV travel and households having shorter SOV trips will be more likely to divert SOV travel to bicycle-like modes. The estimates of the household's share of diverted DVMT, average trip length of diverted DVMT are applied elsewhere to reduce DMVT and increase bike trips  Zero vehicle households are not allowed to divert SOV travel. [`Census PUMS data`]() is used to estimate the models.  

VEHouseholdTravel\ [_ApplyDvmtReductions_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#75-applydvmtreductions-module>) 
Each household's DVMT is adjusted for their [`Travel Demand Management program(s`)]() participation. if any, as well as input from metropolitan-area [`SOV diversion`]() goals. The SOV diversion also increases bike trips (diverted SOV DVMT divided by SOV average trip length).

### **Household Non-vehicle Travel**

VEHouseholdTravel\ [_CalculateAltModeTrips_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#72-calculatealtmodetrips-module>)
This module calculates household transit trips, walk trips, and bike trips. The models are sensitive to household DVMT so they are run after all household DVMT adjustments (e.g. to account for cost on household DVMT) are made. Twelve models estimate trips for the 3 modes in [`metropolitan`]() and non-metropolitan areas, in 2-steps each. The first step determines whether a household has any altmode trips and the second part determines the number of trips.  All of the models include terms for household characteristics (size, income, age mix) and the household's overall DVMT.  Neighborhood factors (population density) factors into all but the bike trip models. For households in metropolitan areas [`transit service level`]() has an impact as well, with transit also sensitive to when residents live in [`urban mixed-use`]() neighborhoods.

# 3. Vehicles & Fuels & Emissions

Identifying [`powertrains`]() and fuels, and associated emissions for all modeled vehicle modes includes some of the most complex datasets used in VisionEval. To simplify for the user, default datasets are included in the downloaded package, having been already processed when the package was built. The user can use these defaults as is, or adjust a constrained set of vehicle, fuel, and emission inputs to represent alternative scenarios. Over time, alternative packages are anticipated to be developed representing different default datasets or policy options. For example, one package may represent a base scenario of federal vehicle, fuel, and emission standards, while another package represents the California zero-emissions vehicle (ZEV) rules and low carbon fue home location's [`CarService level`](). Attributes of each vehicle are then estimated. Using estimates of [`vehicle type`]() and [`vehicle age`]() the model looks in the correct household vehicle sales table, to determine the probability of each powertrain in that sales year, along with its associated [`fuel efficiency`](), etc.  Each household vehicle is assigned attributes consistent with these probabilities. Some EVs are replaced by PHEVs if household VMT and residential charging limitations exist.  

The [`powertrain mix`]() of non-household vehicles - car service, commercial service, transit, and heavy trucks --  is applied to VMT (rather than individual vehicles) in the scenario year (rather than sales year).  There is some input adjustment for average vehicle age and commercial vehicle [`vehicle type`]() share.

Fuels for each vehicle groups can rely on the package defaults, or use one of two input options.  The user can either provide a composite carbon intensity representing all gallons of fuel used for that vehicle group, or provide fuel mix shares (base fuel mix, biofuel additive share), combined with package default lifecycle (well-to-wheels) carbon intensity for the individual fuels.  The resulting carbon intensity per gallon are applied to gallons generated from VMT and vehicle fuel efficiency assumptions. [Concept #5] adjustments fuel efficiency due to reduced speeds from congestion as well as [`ITS-Operational`]() programs, including [`Speed-Smoothing`], and [`EcoDrive`]() programs.

## DEFINITIONS, see [More Definitions](https://github.com/VisionEval/VisionEval/wiki/VE-Definitions---UNDER-CONSTRUCTION#definitions)
*  [`Vehicle Groups`](). VisionEval contains the following vehicle groups.  Light duty vehicles are further split by [`Vehicle Type`]()
    * Household vehicles, including CarService vehicles are considered light duty (roughly less than XX lbs).  
    * Commercial Service Vehicles represent local delivery within Metropolitan areas only, and are assumed to be light duty, but may contain some medium duty (roughly up to 26,000 lbs).  
    * Heavy trucks, represent intercity long-haul freight, and are considered heavy duty (over 26,000 lbs).  
    * Transit Buses are heavy duty, but transit vans are light duty.

Note: Fuel consumption and emissions from [`car services`]() are calculated in conjunction with household vehicle emissions and are attributed to the household. 

*  [`Vehicle Type`]().  Light duty vehicles consist of a mix of [`Light trucks`]() including pickup trucks, sport utility vehicles, vans, and any other vehicle not classified as a passenger car light truck. All others are [`automobiles`](). User inputs must be consistent with assumptions in default package data, which currrently uses this definition.
*  [`Vehicle Table`](). One record for each household of working age [or worker?]
    *  “Owned” for access to vehicles owned or leased by a household, with attributes of [`vehicle type`]() and average vehicle age.
    * [`Car Service Level`](). Either“LowCarSvc” or “HighCarSvc”, based on coverage in the home Azone, for workers without an owned vehicle.
* [`time-to-access vehicle`](). Attribute of owned and CarService vehicles, representing the time to.....
* [`Powertrains`](). Internal combustion engine vehicle ([`ICEV`]()), hybrid electric vehicle ([`HEV`]()), plug-in hybrid electric vehicle ([`PHEV`]()), and battery electric vehicles ([`BEV`]()). 

* [`fuel efficiency`](). Default inputs are in Miles per gallon (MPG) and Miles per kilowatt-hour (MPKWH) (or often more convenient gallons per mile (GPM) and kilowatt-hours per mile (KWHPM)), as well as calculations of Miles per gasoline gallon equivalent (MPGe).Statistics are also kept on the VMT powered by hydrocarbon fuel versus electricity.
* [`fuel blend`]() proportions (gasoline blended with ethanol, biodiesel blended with diesel, renewable natural gas is blended with natural gas)
* [`carbon intensity`]() of fuels (grams CO2e per megajoule)
Note: Energy consumption is calculated in gas gallon equivalents (GGE) or kilowatt hours (KWH) (or both in the case of [`PHEV`]()). Both are converted to equivalent megajoule (MJ) energy values. 

## INPUTS

### **Powertrain and Fuel Options by Vehicle Group** 

|Vehicle Group|Vehicle Types|Powertrain Options|Veh Inputs|Fuel Options|Fuel input options|
|----|--------|-------|----------|----------|----------|
|Household|automobile, light truck|ICE, HEV, PHEV, EV|(default veh mix), age, %LtTrk|gas/ethanol, diesel/biodiesel, CNG/RNG|default, region composite|
|Car Service|automobile, light truck|ICE, HEV, EV|veh mix, age (HH veh mix)|gas/ethanol, diesel/biodiesel, CNG/RNG|default, region composite|
|Commercial Service|automobile, light truck|ICE, HEV, EV|veh mix, age, %LtTrk|gas/ethanol, diesel/biodiesel, CNG/RNG|default, region composite|
|Heavy Truck|heavy truck|ICE, HEV, EV|veh mix|gas/ethanol, diesel/biodiesel, CNG/LNG|default, region composite|
|Public Transit|van, bus, rail|ICE, HEV, EV|veh mix|gas/ethanol, diesel/biodiesel, CNG/RNG|default, fuel/biofuel mix, marea or region composite|

[Add conceptual discussion of input options(see [VE Training Slides](https://github.com/VisionEval/VisionEval/wiki/VERSPM-Training/VE-RSPM_Training_Draft_Slides_3-15-19.pdf), slide 32)

**Fuel Input Options**.  
Three options are available for fuel assumptions. The choices are outlined in the table above and the options described below. User choice of option can vary by [`vehicle group`]() and where applicable, [`vehicle type`]():
(1) Default package datasets.  These may represent federal or statewide fuel policies that apply to all [`metropolitan areas`]() and all [`vehicle groups`] in the model (e.g., state ethanol regulations, low carbon fuel policies). NAs would be placed in all user input files. 
(2) Detailed fuel and biofuel inputs. Values for the proportions of [`base fuels types`]() (gasoline, diesel, compressed natural gas), as well as [`fuel blend`]() proportions (gasoline blended with ethanol, biodiesel blended with diesel, renewable natural gas is blended with natural gas). A third assumption specifies the carbon_intenaity of the fuels (input or default). For example Hvy trucks can be set to 95% diesel, 5% natural gas, with diesel having a 5% biodiesel blend. 
(3) Composite carbon intensity. This option simplifies the process of modeling emissions policies, particularly low carbon fuels policies by bypasses the need to specify fuel types and biofuel blends. Average carbon intensity by [`vehicle group`]() and if applicable, [`vehicle type`]() is specified directly. These inputs, if present and not 'NA', supercede other transit inputs. 
 
Note:  Given that transit agencies in different metropolitan areas may have substantially different approaches to using biofuels, transit vehicles have the option of region or metropolitan area specifications for Options (1) and (2).  
Note: The proportions in option (2) do not represent volumetric proportions (e.g. gallons), they represent energy proportions (e.g. gasoline gallon equivalents) or DVMT proportions.
Note:  Individual vehicles are modeled for households. Other groups vehicle and fuel attributes apply to VMT.  As a result, PHEVs in all but household vehicles should be split into miles driven in HEVs and miles in EVs.

Specific files for each Vehicle group are noted below: [redundant with table above? split table above into V & F?]

* **Household vehicles and fuels**. Household vehicle characteristics by Azone and model run year, including [`vehicle type`]() shares, average vehicle age by [`vehicle type`]().  (optional) Region-wide composite fuel carbon intensity by [`vehicle type`]. AZone availability of residential electric vehicle charging stations by [`dwelling type'](), by modele run year. [azone_hh_lttrk_prop.csv][azone_hh_veh_mean_age.csv]
[region_ave_fuel_carbon_intensity.csv] [azone_charging_availability.csv]

* **CarService vehicles and fuels**.  Car service characteristics by Azone and model run year, including cost per mile by [`CarService Level`](), average age of car service vehicles, and limits on households’ [`substitutability`]() by [`vehicle type`]() for owned vehicles. Region-level inputs on [`powertrain`]() mix by model (not sales) year and (optional) region-wide composite fuel carbon intensity. [azone_carsvc_characteristics.csv][region_carsvc_powertrain_prop.csv][region_ave_fuel_carbon_intensity.csv]

* **Transit.** Transit vehicles characteristics by marea and model run year for [`transit vehicle types`]() (van, bus, rail), including [`powertain`]() mix by model (not sales) year and (detailed option)  fuel-biofuel shares.  Alternatively [`metropolitan area`]() or region-wide composite fuel carbon intensity may be input by [`transit vehicle types`]().[marea_transit_powertrain_prop.csv][marea_transit_biofuel_mix.csv][marea_transit_fuel.csv][marea_transit_ave_fuel_carbon_intensity.csv][region_ave_fuel_carbon_intensity.csv]

* **Freight Vehicles & Fuels.** [`Commercial Service`]() vehicle characteristics ([`Metropolitan areas`]() only) by Azone and model run year, including [`vehicle type`]() shares, and average vehicle age by [`vehicle type`](). (optional) Region-wide composite fuel carbon intensity by [`vehicle type`](). Heavy Truck vehicle characteristics are region-level, including [`powertain`]() mix and composite fuel carbon intensity by model (not sales) year.[region_comsvc_powertrain_prop.csv][region_comsvc_lttrk_prop.csv][region_comsvc_veh_mean_age.csv][region_ave_fuel_carbon_intensity.csv] [region_hvytrk_powertrain_prop.csv]

* **Electric Carbon Intensity.** Electricity [`carbon intensity`]() by AZone and model run year. [azone_electricity_carbon_intensity.csv]


## HOW and [More How-Tutorials](https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#6-vehouseholdvehicles-package)

### **Household Vehicle Table**
[_CreateVehicleTable_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#64-createvehicletable>)
Creates a [`vehicle table`]() with a record for every vehicle owned by the household, and additional vehicle records are added to reach the household’s number of workers. Each vehicle record is populated with household ID and geography fields (azone, marea) and [`time-to-access vehicle`]() attributes. Each vehicle record is either “own” or (worker without a vehicle) assigned access to a [`Car Service level`](), depending upon coverage in the household’s home Azone.

[_AssignVehicleType Module._](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#63-assignvehicletype>)
Identifies how many household vehicles are light trucks and how many are automobile as a function of number of vehicles, person-to-vehicle and vehicle-to-driver ratios, number of children, dwelling unit type, income, density, and urban mixed use (in metropolitan areas).

### **Powertrains And Fuels Defaults.**
[_Load Default Values_](<https://github.com/gregorbj/A`rchive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#81-loaddefaultvalues>).THIS IS NOT RUN WITH THE MODEL. This script reads in and processes the default [`powertrains`]() and fuels files in the package and creates datasets used by other modules to compute fuel consumption, electricity consumption, and via fuel and electricity [`carbon intensity`](), emissions from vehicle travel.

[_Initialize_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#82-initialize-module>).  THIS IS RUN AUTOMATICALLY WHEN THE MODEL IS INITIALIZED.  Optional user-supplied vehicle and fuel input files, if any, are processed (including input data checks). When available, modules that compute carbon intensities of vehicle travel will use the user-supplied data instead of the package default datasets.

### **Assign Household Powertrains And Fuels.**
[_Assign Vehicle Age_](<hhttps://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#65-assignvehicleage>)
Assigns vehicle ages to each household vehicle and [`Car Service`]() vehicle used by the household as a function of the [`vehicle type`]() (household vehicles only), household income, and assumed mean vehicle age by [`vehicle type`]() and Azone. The age model starts with an observed [`(NHTS2001)`]() vehicle age distribution and relationship between vehicle age and income. Adjustments, based on user average vehicle age inputs (household by [`vehicle type`](), car service overall). 

[_Assign Household Vehicle Powertrain_](https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#84-assignhhvehiclepowertrain-module>).  This module assigns a [`powertrain type`]() to each household vehicle.  The age of each vehicle is used with default tables by [`Vehicle Type`]() that identify the powertrain mix of vehicles sold in each sales year. Some adjustment is made for Other default tables identify related characteristics to household vehicles including: battery range, [`fuel efficiency`](), and [`emissions rate`]() . Assignments of EVs may be changed to PHEVs if the battery range is not compatible with estimated day-to-day trip lengths, or lack of vehicle charging availability at the home location. XXX

[_Calculate Carbon Intensity_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#83-calculatecarbonintensity-module>). This module calculates the average [`carbon intensity`]() of fuels (grams CO2e per megajoule) by [`vehicle group`]() and if applicable, [`vehicle type`](). Average fuel carbon intensities for [`transit vehicle modes`]() are calculated by [`Metropolitan area`](), other vehicles are calculated for the entire model region. The module also reads the input average carbon intensity of electricity at the Azone level.

### **Assign Non-Household Powertrains And Fuels.**
[_Calculate Transit Energy And Emissions_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#911-calculateptranenergyandemissions-module>). This module calculates the energy consumption and carbon emissions from transit vehicles in urbanized areas. Assumptions (package default or user input) on[`powertrain mix`]() and fuels for three [`Transit Vehicle types`]() by [`Metropolitan area`](), are applied to associated [`Metropolitan area`]() [`transit service miles`]() for these types [Concept#3]. Assumptions (package default or user input) on average carbon intensity of fuel and electricity by [`transit vehicle modes`]() are then applied to [`Metropolitan area`]() fuel and electricity usage across types to calculate carbon emissions.

[_Calculate Commercial Energy And Emissions_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#910-calculatecomenergyandemissions-module>). The energy consumption and carbon emissions of [`heavy trucks`]() and [`commercial service`]() VMT (no vehicles) are calculated by on-road (not sales) year. VMT shares of [`Commercial Service`]() [`powertrains`]() by [`vehicle type`]() and [`Heavy truck`]() [`powertrains`]() are calculated (package default or user input). Any [`fuel efficiency`]() (MPG and MPKWH) adjustments are then applied, due to policies ([`ecodriving`](), [`ITS speed-smoothing`]()) and/or congestion (including effects of any [`ITS-operational`]() policies)[see Concept #5]. Ecodriving applies only to [`ICE`]() vehicles, and [`ITS-operational policies`]() and congestion apply only in [`Metropolitan area`]().  Both vary by [`powertrain`]() and for commercial vehicles, [`vehicle type`](). Combining [`fuel efficiency`]() and VMT [Concept #2] results in estimates of energy usage (fuel and electricity). Fuel carbon intensity for these modes is calculated by [`Metropolitan area`]() and/or region and applied to fuel and electricity usage to estimate CO2e emissions.


# 4. Congestion  
(VETravelPerformance, VETravelPerformance-emissions/socCosts, Com+PtranEnergy&Emissions; VETransportSupply) ComSvc,HvyTrk, congestion adj to FC split, ITS/Rd performance, fuel economy adj, emissions

[These are grouped because HH VMT is added to VMT generated by other vehicles (ComSvc, HD Trucks) so total VMT can be compared to capacity (Fwy & Art Lane miles)]  
Add conceptual discussion of congestion model & associated figure ([VE Training Slides](https://github.com/VisionEval/VisionEval/wiki/VERSPM-Training/VE-RSPM_Training_Draft_Slides_3-15-19.pdf), slide 33)
How non-HH vehicles are added to enable congestion model (need full VMT vs. lane-miles capacity). Added in simpler way (on-road "stock" veh mix in 5 yr increments vs. LDV-HH veh built from sales mix and HH attributes, eg. age, income) 
Capacity is adjusted by Fwy-Art ITS policies (other than speed smoothing). Congestion model iterates to balance generalized cost btwn Fwy & Arterials (initial plit is provide in set-up inputs, HH able to move more than other vehicles). Speeds used to adjust MPG (varies by powertrain).  MPG are further adjusted by efficiency measures -- [`ecodrive`] & [`speed-smoothing`] operational programs. 

## DEFINITIONS, see [more definitions]()
 * [`road class`]() (freeway, arterial, other)
 * [`urbanized area`]() -- define as used in CalculateRoadDvmt modulexxx
 * [`growth basis`]() -- define, and give options
 * [`road class`]()

## INPUTS, see [more inputs]() and [best practices]()
* **ITS/Operational Policies.** Proportion of DVMT by [road class]() affected by pre-set ITS-Operation policies on Freeways (xxx) and Arterials (xxx). While pre-set policies have built in effectiveness based on PSU research (refxxx),"other ops" provides flexibility for future user-defined freeway and arterial operations program coverage and  effectiveness. [marea_operations_deployment.csv][other_ops_effectiveness.csv]

* **Congestion Fees.** [marea_congestion_charges.csv]
* **EcoDrive Programs.**
* **Set-up Files.** Baseyear DVMT, both urban and state LDV, HvyTruck (default via state/UzaLookup or input) and growth basis for HvyTrk (population or income) and CommService DVMT (population, income, or household DVMT), share of LDV, HyTrk, Bus DVMT on urban roads by [road class]() [region_base_year_dvmt.csv][marea_base_year_dvmt.csv][marea_dvmt_split_by_road_class.csv]
 

## HOW more how, [Tutorials](),or [TrainingNotes]()
VETravelPerformance/ [_LoadDefaultRoadDvmtValues_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#91-loaddefaultroaddvmtvalues>) Information is provided on roadway DVMT by state and urbanized areas including heavy truck DVMT per capita by state, heavy truck DVMT per capita by urbanized area, LDV DVMT per capita by urbanized area, and DVMT proportions by urbanized area, vehicle type (LDV, heavy truck, bus), and road class (freeway, arterial, other). The user can either provide their own data as user inputs or can specify a state and urbanized area and the model will use default data. 

VETravelPerformance/ [_Initialize_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#92-initialize-module>)This module processes and checks user inputs used by several modules in the VETravelOPerformance package are valid (many with several valid options, proportions sum to 1), including those used .
IT IS RUN AUTOMATICALLY BY VISIONEVAL WHEN THE MODEL IS INITIALIZED!

[_Calculate Road Dvmt_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#93-calculateroaddvmt-module>).Estimates heavy truck DVMT and commercial service DVMT. Base year is calculated directly from inputs and model parameters, while future year is a function of the input [`growth basis`](). VMT of [`Metropolitan`]() households and [`commercial service`]() are allocated to Metropolitan urban or non-urban roadways, resulting urban area roadway DVMT is used in calculating urban area congestion. The proportion of each household's DVMT that takes place on urban area roadways is used in to adjust [`fuel economy`]() as a function of urban area congestion. Initial allocations of urban LDV DVMT, urban heavy truck DVMT, and public transit DVMT by [`road class`]() are based on input shares, subject to adjusted during subsequent congestion calculations.

[_Calculate Road Performance_](<>)

[_Adjust Household Vehicle MPgMpkwh_](<>)

# 5. Household Costs & Budgets

Two adjustments are made in response to household budgets.
[`Auto ownership costs`]() are calculated and an adjustment is made to the number of household owned autos if the costs are less than switching to a 'High' level [`Car Service`](), where available (subject to input limits on [`Car Service substitutability`]()). [`Vehicle ownership costs`]() include [`financing, depreciation, insurance`]() (unless in [`PAYD program`]()), [`annual registration fees`](), and [`residential parking fees`]().[redundant definition?]

Additionally, in order to respond to pricing policies and energy costs, VisionEval imposes a budget limitation. Household VMT is constrained such that annual [`vehicle operating costs`]() must stay below a maximum share of annual household income, or budget limit.  A household-specific average annual vehicle operating costs is first calculated, including [`out-of-pocket per mile costs`]() for each household owned and Car Service vehicles used by the household, as well as time-equivalent cost ([`input access times`](), estimates of VMT  at congested speeds, and [`value-of-time`]() input). Vehicle operating costs determine the proportional split of DVMT among household vehicles. Out-of-pocket costs include the energy, [`Maintnance, Rxxx, Tires`], [`road use taxes`]() (including [`EV surcharge`]() and optional calculation of [`fee to fully recover road costs`]()), work/non-work [`parking`](), [`PAYD insurance`](), input share of [`carbon`]() and other [`social costs`](), as well as [`CarService fees`]() by the household. [redundant definition?]

## DEFINITIONS, see [more definitions]()
  * **Vehicle Operating Cost.** Vehicle operating costs include Out-of-pocket costs (used in household budget model) including....While composite operating costs add time-equivalent cost of travel: Fuel (energy), Veh operations (Maintenance, tires and repairs, Pay-as-you-drive insurance mileage fee), per mile fees (Gas and Road use taxes, Pollution taxes (e.g. carbon tax)), Parking charges, and car service fees. Some new terms include:
  * **Access Time.** average amount of time spent on each end of the vehicle trip (owned or Car Service) to get from the origin to the vehicle and from the vehicle to the destination
    * **Social Costs**, including Cost of Carbon and other social costs. Input identifies portion paid by drivers.
    * **Electric Vehicle surcharge**. Equivalent fuel tax paid per mile for vehicles that don't purchase fuel. Input identifies portion of EV [or PH/EV?] vehicle miles subject to the fee.

  * **Vehicle ownership costs.** Includes financing, depreciation, insurance--unless in PAYD program, annual registration fees, residential parking fees.

  * **Car Service substitution probability**. Average likelihood that an owner would substitute car services for a household vehicle (separate values by [`Vehicle Type`]().  For example, if the user assumes that only a quarter of light truck owners would substitute car services for owning a light truck (e.g. because car services wouldn't enable them to use their light truck as they intend, such as towing a trailer), then the light truck substitution probability would be 0.25.

  * **Passenger car equivalent (PCE)** for heavy trucks. PCE indicates the number of light-duty vehicles a heavy truck is equivalent to in calculating road capacity.

## INPUTS, see [more inputs]() and [best practices]()
  * **Household Budget.**  US BLS CES data is used to estimate the maximum proportion of income the household is willing to pay for vehicle operations. The proportion varies with income.
  * **Road Infrastructure Costs.**  For estimating the VMT fee to fully recover road costs, inputs specify road unit costs ($/light-duty VMT or $/lane-mile) for freeway and arterial operation, preservation, modernization, and other. [`Passenger Care Equivalent (PCE)`]() input is used in optional mileage fee for full road cost recovery [[and congestion model?]] [region_road_cost.csv]

  * **Per Mile Vehicle Costs.**  paragraph.....
[azone_vehicle_access_times.csv][azone_fuel_power_cost.csv][azone_veh_use_taxes.csv][region_prop_externalities_paid.csv]
[Optional region_co2e_costs.csv]

  * **Vehicle Ownership costs.** Azone inputs by year includes annual vehicle fees (flat fee and/or tax on vehicle value), and PAYD participation rates, residential parking limitations, that are combined with model-estimated ownership costs (financing, depreciation, insurance)  [azone_hh_veh_own_taxes.csv] [azone_payd_insurance_prop.csv]+ Concept#1[Payd][res pkg]

  * **CarService**.  ..... substitution probability. Concept#1[carSvc inputs]

## HOW more how, [**Tutorials](),or [**TrainingNotes]()

### **Auto Ownership Cost & Adjustment**
[_CalculateVehicleOwnCost_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#66-calculatevehicleowncost>).
Average vehicle ownership costs are calculated for each vehicle based on the vehicle type,  age, and annual VMT (financing, depreciation, and insurance), annual registration fees (flat and ad valorum),  combined with any residential parking fees (if household exceeds free parking limits). To do so, PAYD insurance participation is assigned based on household characteristics (drivers by age, annual mileage, income, location type, vehicle type and age) and input PAYD insurance program participation.The ownership cost is converted into an average vehicle-specific ownership cost per mile by dividing by estimated household DVMT per vehicle.

NOTE:  PAYD insurance does not affect the cost of vehicle ownership when determining whether a household will substitute car services for one or more of their vehicles. It does affect the out-of-pocket operating cost used in budget limitations on household VMT.

[_AdjustVehicleOwnership_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#67-adjustvehicleownership>).
Household vehicle ownership is adjusted based on a comparison of the cost of owning versus 'high' car service per mile rates[Concept #2], where available. The module identifies all household vehicles in a 'High' car service area, where the car service mileage rate exceeds the household's estimated [`vehicle ownership cost`]() per annual household VMT. The Household's [`VehicleAccess table`]() entry changes from 'Own' to 'HighCarSvc' for these vehicles, randomly limited by input assumptions regarding the average likelihood that an owner would substitute car services for a household vehicle (separate values are specified by [`Vehicle Type`]()). Other auto ownership values are also updated (insurance, autos total vehicles, etc.).

### **Auto Operating Cost & Adjustment**

[_CalculateVehicleOperatingCost Module_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#97-calculatevehicleoperatingcost-module>).
A composite per mile costs are calculated as out-of-pocket cost for various household and CarService vehicle VMT (see below) is combined with cost equivalent of travel time (access and VMT times average speed). Total costs result from applying this vehicle-specific cost rate to each vehicle's DVMT, where DVMT is split among household vehicles (including car services used by household members) as a (reciprocal) function of this vehicle-specific composite cost rate:
* **Vehicle maintenance, repair, and tire cost** [`(MRT)`]() is calculated as a function of the [`vehicle type`](), [`vehicle powertrain`]() and vehicle age is calculated based on data from the American Automobile Association (AAA) and the Bureau of Labor Statistics (BLS). 
* **Fuel and energy costs** are calculated as energy rates time average fuel efficiency (miles per gallon or Kwhr electricity). 
* **Gas taxes** ($/gallon or EV vehicle surcharge tax)  .....
* **Other Road Cost Recovery taxes** (i.e. VMT tax) is a user input. If the (optional) [BalanceRoadCostsAndRevenues module]() is run, an extra VMT tax is calculated that recovers household share of road costs, consistent across all model households.
* **Congestion fees** is calculated from the average congestion price ($/mile) calculated for travel in urban roads in the Marea multiplied by the proportion of household travel occurring on urban roads[what is this?]. 
* **Carbon tax** & **other social cost fees**: Carbon cost per mile is calculated as the input price of carbon times the average household emissions rate (grams/mile), a DVMT-weighting of all vehicles in the household.  Of the other social costs, some are per gallon (non-EV vehicle miles) others per mile (regardless of powertrain).  The full per mile costs are discounted to only reflect the input [`proportion of social cost paid by user`]().
* **Parking costs**: Daily parking costs from work parking costs (workers who pay for parking) and other parking cost (cost of parking for shopping, etc.) are summed and divided by the household DMVT. [move from Concept 1?]
NOTE:  Residential parking costs are included in the vehicle ownership not per mile cost calculations. 
* **Pay-as-you-drive (PAYD) insurance**: For participating households the sum of the annual insurance cost for all the household vehicles is divided by the annual household VMT.
* **Car-service costs**: The cost of using a car service (dollars/mile) is a user input by car service level (low, high).

[_Balance Road Costs And Revenues_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#99-balanceroadcostsandrevenues-module>).
Optionally, an extra mileage tax ($/mile) for household vehicles needed to make up any difference in the cost of constructing, maintaining, and operating roadways and the revenues from fuel, VMT, and congestion taxes. 
Optionally, an additional mileage fee ($/mile) on household travel is calculated that would fully pay for roadway costs attributable to household vehicle travel. The cost of existing and new freeway and arterial lane-miles by Marea is calculated from the difference in input lane-miles relative to the base year and input unit road costs (constructing, maintaining, and operating). Reductions in lane-miles are ignored. The proportion of road costs attributable to households is set as the ratio of household DVMT divided by the sum of household (including CarService), commercial service, and car-equivalent heavy truck DVMT (multiply by [`PCE`]()).  [[Average road taxes collected per household vehicle mile are calculated as a weighted average of the average road tax per mile of each household (calculated by the 'CalculateVehicleOperatingCost' module) using the household DVMT (calculated by the 'BudgetHouseholdDvmt' module) as the weight. -- Doesn't annual veh reg fee also contribute?]]

[_BudgetHouseholdDvmt_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#98-budgethouseholddvmt-module>).  
Household DVMT is adjusted to keep within the household's vehicle operating cost budget. The maximum proportion of income the household is willing to pay for vehicle operations is estimated based CES data, where the proportions vary with income. The household's DMVT is then reduced as needed to keep annual vehicle operating cost within that share of the household's annual income. Annual vehicle operating costs include the household's DVMT times their own [`per mile vehicle costs`](), adding credits for selected annual payments (annual work parking fee if in a [`work parking cash-out program`](), annual vehicle insurance if in a [`PAYD insurance program`](), and annual auto ownership costs if [`car service program`]() reduced auto ownership). The module relies on aggregate survey data from the U.S. Bureau of Labor Statistics (BLS) Consumer Expenditure Survey (CES) for years 2003-2015.


# 6. Local policy actions
My idea here is to describe all policy action inputs in one place.  Perhaps this is a separate page that organizes the inputs much like [filesummary XLS](https://github.com/VisionEval/VisionEval/wiki/VERSPM-Training/VE-RSPM_File_Summary_20190226.xlsx) or [inputs by geo](https://github.com/VisionEval/VisionEval/wiki/VERSPM-Training/VE-State_Inputs_by_Geo.pdf), that then further links to input details? 

## **Road Supply and Intelligent Transportation Systems**
Roadway supply is a predictor for household travel, regional congestion, and used as an indicator for auto ownership. Congestion levels and associated speed reductions are calculated considering the traffic loads and inputs regarding the deployment of traffic operations programs. Operational strategies that smooth out traffic flow using ramp metering, incident response, traffic signal timing, and access management tools. Smoother, more consistent traffic flow results in reduced congestion and emissions as stop/start and idling time goes down. These policies maximize investment in the existing transportation system. 
* Lane Miles: Overall Freeway  & Arterial Lane Mile inputs by year represent system capacity that are compared with household VMT along with and VMT by other vehicle groups.  
* ITS-Operations Policies:  
  * Freeway Incident Response
  * Freeway Ramp Metering
  * Freeway Active Traffic Management
  * Arterial Access Management
  * Arterial Signal Coordination
  * Arterial Signal Optimization

## **Transportation Options**
Bicycle and light vehicle utilization is represented as the share of single occupancy vehicle trips that are diverted to active modes. Households are identified as participating in a car‐sharing program (with adjustments to auto ownership), based on the characteristics of the household and the extent of available car‐sharing programs. Households and workers are designated as participating in a number of TDM (transportation demand management) programs based on program deployment and household characteristics.

## **SOV Trips Diverted to Bicycles**
In the model, bicycle promotion is represented as the level of diversion of single occupancy vehicle (SOV) trips to light vehicles, including bicycles, electric bicycles, scooters, segways, and other light vehicles that may occur in the future. The Oregon Household Activity Survey provided a baseline mode diversion to light vehicles for trips less than 20 miles. 
Workplace TDM 
* Workplace Transportation Demand Management (TDM) is modeled as the percentage of employees covered by TDM programs 
Home-based TDM
* Home-based Individualized Marketing Program (IMP) is modeled as the percentage of households covered by IMP programs.

## **Car Sharing**
Car sharing, a membership-based system of short-term automobile rental, is also tested as a demand management strategy. Car sharing services provide benefits of a private vehicle, but without the costs associated with ownership, such as traditional auto loans, maintenance, and insurance costs. Access to car share vehicles, whether peer-to-peer or company-owned, can encourage households to reduce the number of vehicles owned. This reduced auto ownership can lower household transportation costs significantly. Car sharing also provides additional transportation options and mobility benefits for households that do not own a car.

* Transportation Network Vehicle Deployment
* CarService Service Attributes & Fees
Note:  A low level of TNC indicates a taxi like level of service, a high level indicates an on-demand level of service that would allow more people to forego owning a personal auto.


## **Transit Service**
Public Transportation access provides vital transportation connections, helps to alleviate congestion, and can reduce reliance on personal automobiles. Revenue miles includes all modes reported in the National Transit Database. Transit Vehicle types include Van, Bus, Rail.
* Transit Revenue Service
Transit is modeled by the revenue service miles in the region and reflects the different types of transit service; bus, Bus Rapid Transit, Light Rail, and demand response. Higher levels of transit service allow households to own less vehicles, reduce dependence on the automobile, lowering pollution and household transportation costs
* Transit Vehicle Powertrain
Internal Combustion Engine (ICE), Hybrid Electric, Electric Vehicle
* Transit Fuel Mix
Diesel, gas, compressed natural gas, biodiesel, ethanol

## **Parking**
The cost of parking can influence household VMT. How much each household pays for parking is based on inputs on the proportions of employees and non‐work trips that pay for parking, and parking rates.
* Average Parking Rate
Parking fees are community-led actions averaged across the MPO area. 
* Worker Parking
This measures the percent of workers who pay for parking at their place of work. Workers who must pay for parking at their place of employment have more incentive to switch to a non-auto mode of transportation for their work trips.
* Cash-Out Parking
Cash-out-buy-back programs are generally offered by employers that own employee parking lots or Transportation Management Associations (TMAs). They shift the burden of costly parking from the employer to the employee. The employee is paid for the parking space and can opt to use it to pay for continued use of the parking space or pocket the money and use multi-modal transportation options. Such programs impact travel behavior, reduce the demand for parking and are most effective when coupled with multi-modal transportation incentives.
* Residential Parking
This measures the average amount of parking for each household in the region, by single-family, multi-family, and group quarters. Limited parking availability is a disincentive to owning multiple automobiles.
 
## **Pricing** 
Household travel costs are influential on the amount of travel. They are calculated from the amounts of miles driven combined with fuel/electricity consumed, fuel and operating costs, fuel taxes and fees, PAYD insurance, and other external costs. Gas taxes, annual vehicle fees, OreGo and additional VMT fees are used to recover the capital and maintenance cost of roads.  Carbon pricing and congestion charges are used to reduce or recover indirect social costs of travel. The STS-Vision assume fees recover 100% road and social costs.
* State & Local Gas Tax
* State & Annual Vehicle Fees
* Congestion Charge
* Pay As You Drive Insurance
PAYD insurance charges insurance rates and fees based on the number of miles driven rather than a flat annual rate. 
Vehicle Miles Traveled Fee
* A VMT fee is a fee charges roadway users per each mile of vehicle travel to cover road building, operations, and maintenance costs. Such a fee would move towards full-cost pricing and are some of the most effective policies related to travel behavior as it would price how much individuals drive regardless of vehicle or fuel type. A VMT fee has the potential to replace the gas tax.

## **Vehicles and Fuels**
The attributes of the vehicles , including fuel type and fuel efficiency, have a significant impact on  emissions levels, vehicles ownership rates, and vehicle miles traveled. The drivetrains of passenger vehicles could change significantly in the next 20 years. Assumptions about the future vehicle fleet, fuels, and technology can result in significant changes in air quality, fuel consumption, and household costs. 
* EV Charging Availability
* Local Electric Carbon Intensity
* Light Duty Commercial Vehicles
* Local CNG/RNG
* Light Duty Household Vehicles
  Sale Year Mix- Auto & Light Truck
  Sale Year Mix MPG- Auto & Light Truck

## **Land Use**
Unlike pricing, vehicles, and technology considerations, local governments exert a strong influence over the design of communities, including the amount of mixed-use development and the provision of transportation options. Due to the synergistic effects of these inputs, land use, housing type, parking pricing, light vehicle/bicycling promotion, and transit service are bundled into the community design category. By increasing densities, encouraging transit ridership and alternative modes and dis-incentivizing auto trips by increasing parking fees, these inputs, in combination, are especially effective towards reducing emissions. 

## **External Factors**
* Household Growth Rate
External socio-demographic factors such as population growth, household size, and income growth directly impact mobility, livability, and air quality. As a household-based model, assumptions of how these variables change over time act as the foundation of the model. Although the future is uncertain, the MPO greenhouse gas target rule and the Statewide Transportation Strategy specify our best estimate for these inputs in 2010. Testing differing levels of these variables demonstrates the resiliency of adopted plans to an uncertain future. Forecast fuel price, another uncertain external factor, is discussed with state-led pricing options.
* Population Demographics
Demographics have a large impact on housing and travel demand. The sensitivity tests evaluated alternative population growth and alternative household size assumptions. 
In the adopted plans scenario, the future household size is held constant at 2010 levels. Although most studies show reductions in household size, a realistic value is unclear. Instead, sensitivity tests include a lower household size. 
* Household Income
Travel typically increases with higher incomes, reflecting more consumption and more recreation/vacation activities. Income growth is tested as average annual per capita income growth, beyond the growth that is expected to occur with inflation. 
* Pattern of Growth
The adopted plans scenario uses the Comprehensive Plan allocation of population forecasts reflected in the RTP. Alternate scenarios can reflect higher or lower population growth in the existing pattern, or redistribute the growth pattern in the region. 


# 7. Performance Metrics

VisionEval generates a large set of performance metrics at varying summary levels. Several pre-defined metrics are compiled for mobility, economic, land use, environmental, and energy categories in each model run. They can be tabulated for individual scenarios or compared to other scenarios, as well as visualized using VEGUI. 

The assumptions, data, and calculations required to compile the metrics are quite complex, and a substantially amount of the VisionEval inputs and code are devoted to this task. Default values have been compiled from a variety of sources, enabling the user to begin using VisionEval without acquiring the domain knowledge that would enable them to build the input data themselves. The assumptions and inputs can be modified by advanced users, as all of the parameters are specified as input data. It is planned that several different databases will be contributed by users and vetted by the VisionEval community, enabling a variety of different futures to be simulated.  

* CONCEPTS

The generation of performance metrics begins with the compilation of daily vehicle miles of travel (DVMT) by vehicle type and their allocation to three roadway classes (freeways, arterials, other) at the statewide and urbanized area levels. 

The performance metrics are generated through several steps:

+ Default parameters describing how daily VMT (DVMT) is allocated to vehicle types and roadways classes are loaded. A series of pre-defined a proportions are used, to include ratios of heavy truck DVMT to population at the state level and proportions of DVMT by vehicle type and road class across the state. These data were originally gleaned from the [2010 Highway Statistics](https://www.fhwa.dot.gov/policyinformation/statistics/2010/) and the Edition 31 of the Transportation Energy Data Book (TEDB). Annual [Highway Statistics updates](https://www.fhwa.dot.gov/policyinformation/statistics.cfm) are available through 2017 and the TEDB is now in [Edition 37](https://tedb.ornl.gov/), enabling advanced users to update these data if desired.
+ An extensive check of user-defined inputs is carried out to identify missing or illogical data. These range from checking assumed growth rates for truck and commercial service vehicles to completeness of the data required for vehicle powertrain and emissions calculations, allocation of demand to roadway classes and vehicle types by area type. The module used to compile the performance metrics is then initialized with these data.
+ DVMT estimates are calculated based upon allocating the previously-predicted levels of travel demand to roadway classes within the simulated areas. For households the DVMT results from the travel simulated for the modeled year, while heavy truck travel is calculated from the base year based upon exogenous growth factors. The heavy trucks and commercial service vehicle values are calculated based on observed proportions or can be asserted to change over time. 
+ Road performance metrics are calculated based on the DVMT estimates, to include estimates of average speed and delay by roadway classes and congestion levels. The allocation is driven by distributions of these traffic properties from sources such as the [Urban Mobility Report](https://mobility.tamu.edu/umr/), which provides data specific to each metropolitan area. 
+ Adjustments are made to observed or predicted fuel and electric energy efficiencies resulting from congestion levels predicted in the previous step, as well as assumed future levels of speed smoothing and eco-driving practices. The adjustments are carried out by metropolitan area and vehicle type.
+ The vehicle operating cost (VOC) is used to allocate DVMT across all vehicles in each simulated household. The average out-of-pocket costs are calculated, as well as social and enviromental costs and road use taxes. These metrics are all calculated per mile of vehicle travel. 
+ The average household DVMT is adjusted to fit within household VOC budgets. If the calculated DVMT exceeds the maximum amount the household is assumed to be willing to pay their DVMT is reduced to fit within the budget.
+ An extra mileage tax is calculated for household vehicles needed to make up any difference in the cost of constructing, maintaining, and operating roadways and projected revenues from fuel, VMT, and congestion taxes. The costs and revenues are calculated based upon assumed rates per mile for the modeled region.

The intermediate data generated during these steps are compiled as systemwide performance metrics, both in absolute and per-capita terms. Traditional transportation network metrics such as VMT, vehicle and person hours of travel, and total delay are easily compiled by defined areas within the model. Likewise, emission estimates and fuel consumption are tabulated. These can be viewed in standard reports, but often more effectively view in the VEGUI dashboard, especially when comparing such values between scenarios. 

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

_Specific list of metrics under each category above could correspond to standard CSV/GUI outputs we are working on. ODOT outputs use classification above, like in [RV Strategic Assessment Report](https://www.rvmpo.org/images/studies/2015-strategic-assessment/Strategic_Asessment_Final_Report.pdf)  (Table 2 basic scenarios & appendix Table 3C for selected unidimensional multiruns)._

* EXPORTING DATA

Most of the data generated during a VisionEval model run can be exported using [exporter.R](https://github.com/VisionEval/VisionEval-Dev/blob/development/sources/tools/exporter.R) if desired for further analyses. The user can mine and visualize the data using a variety of open source and proprietary tools.  This provides the user with considerable flexibility for creating more detailed statistics than those provided by the program, as inputs to other models (e.g., emissions models, economic impact models) and visualization tools, and compilation of additional performance metrics.

_Add a matrix that maps the outputs to the "influencing variables", so people know what levers to get that outcome, and diagnostics can figure out why expected output did not occur. I've created such a [cheat sheet](https://github.com/VisionEval/VisionEval/wiki/documents/RSPM-TFLmodelVariables_May2017.pdf) for PSU multi-modal model equations (input variables for each equation), but is still too detailed (eg. equations for urban & non-urban and trips & trip length), or maybe keep detailed version for elsewhere, and less detailed version for here.  There is also the Q of how to represent secondary effects,eg. income impacts auto-ownership, which indirectly impacts bike usage. Alternatively could just discuss each topic and influencing factors in text._

* BEST PRACTICES

Considerable work has gone into the design, estimation, and verification of the calculations and the data used for them. Most of the underlying data can be revised or replaced by advanced users, but there are otherwise few user-defined inputs or options. In a sense there are few best practices that typical users will need to consider:

+ Staying within the same data series used to build the default datasets is recommended, as it ensures that underlying methods of creating the data are consistent and well-understood. For example, the congestion estimates by metropolitan areas from the [Urban Mobility Report](https://mobility.tamu.edu/umr/) is not only consistently calculated by urban area, but also benefits from a widely accepted methodology refined over two decades of experience.
+ Users not intimately familiar with the underlying modules are encouraged to change on parameter or assumption at a time and to carefully evaluate the effects compared to previous run using the default inputs.
+ It might be tempting to zero out the social costs associated with VOC calculations under the presumption that users do not perceive or pay them. The differences between perceived out-of-pocket and full-cost accounting is important when using behavioral models, but correctly simulating user perceptions are not the point in VisionEval. Rather, an unbiased and objective analysis of future consequences of decisions and trends are desired. Thus, full-cost accounting metrics such as social costs and extra mileage taxes should simply be ignored when ranking alternatives rather than removing them from the simulation, as they are outcomes rather than factors that influence allocations or other modules within the model. 

# 8. Scenarios
What is a scenario, [what to do with results]
spin-off from reference scenario(s)
one dimensional vs. multi (household synthsis run in all runs), 
VEGUI with multiruns
Best Practices/Use case

# 9. Setup & Validation

Setting up the model includes the steps required to apply the model for a given study. It is somewhat related to validation, both for informing what types of studies that VisionEval are appropriately sensitive to and interpreting the results.

## 9.1 Setup

VisionEval uses a graphical user interface (VEGUI) that is recommended for most users. Through the GUI the user can enter the data required to run model, to include viewing and adjusting default inputs and parameters. The user can also review and visualize the model outputs, to include the performance metrics described in the previous section. The rest of the steps required to run the model in the background are handled by VEGUI. Previous runs can be reviewed in the GUI, to include tutorial examples. References for learning more about VEGUI include:

+ A [video tutorial]() explains the layout of the VEGUI and walks the viewer through running and visualizing a simple scenario.
+ A [brief tutorial](https://github.com/visioneval/VisionEval/wiki/VERPAT-Tutorial-Running-the-Model) on how to set up and run VERPAT through VEGUI is part of the [VisionEval wiki](https://github.com/visioneval/visioneval/wiki).

An important companion feature of VEGUI is the VEScenarioViewer. The latter allows the user to build, run, and compare multiple scenarios in a graphical environment. The many different available performance measures can be visualized, enabling users to zero in on those with the greatest differences or sensitivity to actions or assumptions coded within each scenario. Further information about the VEScenarioViewer include:

+ An [introductory video tutorial]() explains basic VEScenarioViewer functionality and use.
+ A separate [video tutorial]() shows how VEScenarioViewer can be used to compare two different scenarios.
+ The viewers are customized for the VisionEval models they work with but display nearly identical information. A [VERPAT example](https://htmlpreview.github.io/?https://github.com/VisionEval/VisionEval/blob/master/sources/VEScenarioViewer/verpat.html) and [VERSPM example](https://htmlpreview.github.io/?https://github.com/VisionEval/VisionEval/blob/master/sources/VEScenarioViewer/verspm.html) illustrate typical comparisons. 

Advanced users can run VisionEval by creating or modifying R scripts. The user is responsible for entering all inputs. Running VisionEval from scripts provides maximum flexibility in how scenarios are created and tested, capture intermediate outputs, and testing new or modified objects. For example, an advanced user might automatically build scenarios from a control file that varies certain inputs and writes the necessary input files rather than manually coding and running each of them.

## 9.2 Validation

_I would remove the following text, as it duplicates material above:_

```{
(VETravelPerformance/LoadDefaultRoadDmtValues)

VETravelPerformance/ [_LoadDefaultRoadDvmtValues_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#91-loaddefaultroaddvmtvalues>) Information is provided on roadway DVMT by state and urbanized areas including heavy truck DVMT per capita by state, heavy truck DVMT per capita by urbanized area, LDV DVMT per capita by urbanized area, and DVMT proportions by urbanized area, vehicle type (LDV, heavy truck, bus), and road class (freeway, arterial, other). The user can either provide their own data as user inputs or can specify a state and urbanized area and the model will use default data. 

VETravelPerformance/ [_Initialize_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#92-initialize-module>)This module processes and checks user inputs used by several modules in the VETravelOPerformance package are valid (many with several valid options, proportions sum to 1), including those used .
IT IS RUN AUTOMATICALLY BY VISIONEVAL WHEN THE MODEL IS INITIALIZED!
```

Validation is the assessment of a model's suitability for its intended purpose, often informed by comparisons against information not used in its original development. In traditional transportation planning models the comparison of observed versus modeled link flows is often a key component of validation. VisionEval is a data-driven model in that most of its inputs values are exogenously defined rather than emergent behavior from complex mathematical equations. Its aggregate representation of travel demand dictates that it be validated at the same level, with an emphasis on a wider number of comparisons than many traditional models.

The metric used in validation can range from relatively few, such as per-capita mobility estimates (e.g., VMT and VHT by mode), to a large number of more detailed targets. Examples of the latter include comparisons to external sources (e.g., HPMS data, DMV data), sensitivity tests of key variables, and comparisont to comparable communities. An example of detailed validation criteria [used by the Oregon DOT]() provides examples of these targets. 

```{
see ODOT's VE-validation_AAMPO_20190614.docx
```

There are several options for making adjustments in order to calibrate and validate the models. These adjustments vary in difficulty, and the most appropriate approach varies by module. From easiest to most difficult the options for making adjustments are:

+ _Self-calibration:_ Several of the modules are self-calibrating in that they automatically adjust calculations to match input values without intervention by the user.[Selected value should be validated to confirm the calculations are done correctly]
+ _Adjustment of model inputs:_ Some modules allow the user to optionally enter data that can be used to adjust the models to improve their match to observed conditions.
+ _Model estimation data_: Several modules use data specific to the region where the model is deployed, such as household synthesis. Functions within each module generate cross-tabulations required from these data.  PUMS data from Oregon were used to develop the original models, and should be replaced with PUMS data for the modeled area.
+ _Model estimation scripts:_ An advanced user or developer can make adjustments to the model code itself in order to facilitate better matching observed local behavior or patterns. This, of course, is the most difficult option and opens up potential for significant errors, but it is possible for users that know what they are doing.

The main validation targets have historically included household income, vehicle ownership, vehicle miles of travel, and fuel consumption. The number of workers and drivers within each geography have recently become more widely used. These statistical comparisons can be made for the modeled area as a whole or for large geographies nested within them (e.g., Azones, Mareas). 

## 9.3 More How
Adjustments can be made to specific modules within each package:

Essential...vs. fine tuning
[using local PUMS is necessary, PowertrainsAndFuels is good practice, most others are fine-tuning]
[can we put more meat in 7.1, classify by importance, show more detail on necessary, and have this be a drill-down detail on another page?]
[Can we group these by the concepts, or by the bulleted types in 7.1?  "package" organization are obtuse for basic user]
+ The `VESimHouseholds` package processes PUMS data to derive parameters for several of its sub-modules. The default PUMS files in the `inst/extdata` folder from Oregon should be replaced with data for the area they are modeling. Some adjustments specific to simulated households by Azone include:
    + The average household size (`AveHhSize`) and proportion of one-person households (`Prop1PerHh`) can be set in the [azone_hhsize_targets.csv]() file.
    + The relative employment rate by age group by Azone can be specified to match observed differences across a metropolitan area or levels at various points of economic cycles. These changes are coded in the optional [azone_relative_employment.csv]() file. The relative employment rate is relative to the average employment rate for the worker group in the PUMS data (e.g., a value of 0.5 would be entered if the employment rate for 20-29 age group in one Azone was half the employment rate for persons in that age group in the metropolitan area).
    + The prediction of household income as a function of workers by age group and per captia income can be adjusted in the [azone_per_cap_inc.csv]() file. Note that adjustments to the relative employment rate described above will influence affect the distribution of incomes across households.

+ The `VELandUse` package also uses the PUMS data, which can be further adjusted in two ways:
    + The mix of single family versus multi-family households will reflect local patterns if PUMS data for the modeled region are used instead of the default data from Oregon.
    + The proportion of households residing in mixed-use neighborhoods within each Bzone can optionally be set in the [bzone_urban-mixed-use_prop.csv]() file. Such adjustments are subjective, as the definition of "urban mixed-use" neighborhoods [derived from the Claritas data](https://nhts.ornl.gov/2009/pub/DerivedAddedVariables2009.pdf) in the [NHTS](https://nhts.ornl.gov/) are imprecise. 
    
+ Most of the parameters in the `VEHouseholdVehicles` package are self-calibrating. However, the relative driver licensing rate by age group can be coded in the [region_hh_driver_adjust_prop.csv]() file. 
+ There are few opportunities to adjust the parameters in the `VEHouseholdTravel` package, as most are derived from the NHTS and PUMS input data. Note that the optionally specified driver licensing rates described above can substantially affect daily household VMT. It is possible to specify the percentage of household SOV travel diverted to bicycles in the [azone_prop_sov_dvmt_diverted.csv]() file to better match observed local values. 
+ The default data inputs in the `VEPowertrainsAndFuels` package substantially affect modeled fuel consumption and vehicle emissions rates. These default inputs are contained in the `inst/extdata` folder of the source package. Note that the package needs to be built (installed) from the source package after adjustments have been made in order for the changes to have effect. 
+ The `VETravelPerformance` package is self-calibrating. However, the user must provide several estimates used as constraints during that process:
    + Estimates of urbanized area light-duty vehicle and heavy truck DVMT (`UrbanLdvDvmt` and `UrbanHvyTrkDvmt`, respectively) must be coded in the [marea_base_year_dvmt.csv]() input file. 
    + The user must also provide a regional estimate of heavy truck DVMT (`HvyTrkDvmt`) in the [region_base_year_dvmt.csv]() that is consistent with the urbanized area heavy truck DVMT estimates.
    + The user should check the basis used for estimating commercial service DVMT (`ComSvcDvmtGrowthBasis`) and heavy truck DVMT (`HvyTrkDvmtGrowthBasis`).

## 9.4 Key Considerations
[Great to have this in 1 place! Group by Concept?]

The experience to date suggest that several model inputs and assumptions can be changed to better match observed local patterns and trends:

+ The choice of geographies used in VisionEval can influence validation results. For example, if economic conditions or driver licensing rates vary significantly across the modeled area it might be a good idea to define Azones to reflect those differences. 
+ PUMS data for the modeled region should be used in place of the Oregon data used in the original development of the model. This is done by simply replacing the PUMS data in the `inst/extdata` folder with local data, which are then processed by several modules as part of a normal model run. [I think you have to rebuild the package, need to show how or have FHWA do this for you, keep options available for download]
+ Care should be taken in choosing the validation targets to match model predictions. VE household travel modules predict household travel regardless of where the travel occurs within the modeled region. Therefore the results should be compared with household survey data which provide similarly defined estimates. 
+ Care should similarly be taken in comparing the model results with daily roadway VMT data, such as those reported in Highway Statistics reports or imputed from annual HPMS estimates. If such comparisons are made the model estimates of roadway DVMT calculated by the `CalculateRoadDvmt` module should be used for comparison.[rather than HPMS data that is defined as all vehicles but only those miles on roadways within a specific geography.]
+ If modeled DVMT matches validation data but fuel consumption does not (e.g. light-duty vehicle fuel consumption reported in Highway Statistics), the values in [ldv_powertrain_characteristics.csv]() for current and past years can be adjusted to achieve a match. Fuel consumption may not match for several reasons such as:
    + The definition of crossover vehicles as light trucks vs. autos used in the vehicle type model does not match the average fuel consumption characteristics in the [ldv_powertrain_characteristics.csv]() file.
    + The average fuel consumption characteristics in [ldv_powertrain_characteristics.csv]() do not represent real world fuel economy.
+ If validation data are available for commercial service vehicles, heavy trucks, and public transit vehicles changes can be made to the respective powertrain characteristics files for those vehicle types to match observed values.
+ If the modeled road DVMT estimates match for the base year but not for prior years the modeled household DVMT trends should be checked against road DVMT trends. In particular, check whether reduction of DVMT (or reduction of DVMT growth rate) observed during the [Great Recession](https://en.wikipedia.org/wiki/Great_Recession) and increase in DVMT (or increase in the DVMT growth rate) afterwards are reflected in the modeled household DVMT. If not, the values in the following files should be checked and adjusted if warranted:
    + Young persons that moved back in with parents during recession and left afterwards when earning more should be accounted for in [azone_hhsize_targets.csv]()
    + The lower incomes during the recession should be reflected in the [azone_per_cap_inc.csv]() file
    + Lower employment rates, especially in certain age groups, should be reflected in [azone_relative_employment.csv]()
    + The reduction in driver licensing rates among young drivers should be accounted for in the [region_hh_driver_adjust_prop.csv]() file
 
I suggest deleting this part:
```{}
## 8.3 Best practices
## 8.2 Definitions -- DELETE???
[Group last 3 "concepts" policy levers, perf measures, Valication, that don't have def'n, inputs, outputs?]
There are no definitions that are unique to validation beyond the conceptual considerations noted above. However, the hierarchical nature of [geography in VisionEval](https://github.com/visioneval/visioneval/wiki/VERSPM-Training/VE-RSPM_Inputs_by_Geo.pdf) must be kept in mind, as many of the optional inputs that can used to influence validation outcomes described in the next section are coded at different levels of geography.
```