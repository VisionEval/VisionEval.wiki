# Concept Primer

<!-- NOTE: This page will be a cliff-notes version of [Mar2019 VE Training notes](https://github.com/gregorbj/VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md) which better integrates with other existing wiki resources, and can be used in training. -->

## Introduction

VisionEval differs from traditional travel demand models both in how it works and what kind of planning concerns it helps to address. This **Concepts Primer** provides a quick introduction approach to the unique features and applications of VisionEval. It reviews the main model components and key concepts at a high level, to assist new users in understanding concepts they will apply as they set up scenarios, develop inputs and evaluate outputs.  Links to more detailed documentation will allow the reader to delve further into each topic, as they choose.

Throughout this primer, segments of a training recorded in September 2019 are included. This first video presents the key concepts in VisionEval as well as the geography:

<a href="http://www.youtube.com/watch?feature=player_embedded&v=-ylFbyLfhbw?start=4690
" target="_blank"><img src="Training/VE_Training_PSU_Overview.png" 
alt="VisionEval Training Concepts Overview" width="300" height="166"" border="5" /></a>


## What can I do with VisionEval?

Structurally, VisionEval may be described as a "disaggregate demand/aggregate supply" model. That is, it combines rich demographic and socioeconomic detail from a synthetic population with aggregate treatments of travel (multi-modal VMT and congestion without explicit trips, or transport networks). The implication of the "aggregate supply" model is that VisionEval cannot be used to evaluate performance of specific projects or corridors.

What VisionEval can do, and even makes especially simple, is to evaluate large numbers of scenarios and explore how combinations of alternative future conditions might affect performance measures. Travel demand models, whether built using traditional trip-based or more contemporary activity-based techniques, sacrifice network detail for flexibility.  It is difficult in such models to capture novel behaviors such as an increased propensity to use inexpensive ride-hailing services, or to express shifts in vehicle ownership and occupancy that may be influenced by multiple factors some of which have not yet been observed. Yet these potential shifts are often very important for assessing the potential of pricing, investment strategies or other policy priorities. VisionEval also makes it relatively simple to explore risks and opportunities that may eventually be realized as new transportation options mature.

VisionEval won't help us determine if a particular highway segment should be built or upgraded, or what kind of transit service improvements should be extended into new areas. But it can help us look at the market for new technologies, and explore future scenarios that are based both on changed circumstances (altered demographics, increased congestion, or alternate road pricing strategies) as well as on changed behaviors (including behaviors that _might_ happen, but that we have not yet observed because the key enabling technologies are too early in their deployment). VisionEval results can be explored in detail by market segment, asking questions about how benefits might be distributed regionally, and what overall system performance might look like.

Ultimately, VisionEval is a system for asking a very broad range of "what if" questions about how the transportation system might perform, and how its benefits and costs might be distributed over the community.  It can efficiently process hundreds of scenarios looking at many different types of interventions, alternative policies, and hypothetical future conditions and travel behaviors. The results can inform strategic questions, helping decision makers answer questions such as "What are our options for achieving this performance result?" or "What are our risks if new transportation technologies develop in these different ways?"

Using VisionEval to answer such questions does not make other types of modeling obsolete (such as travel demand models or corridor microsimulations). Instead, it helps to determine what is worth the effort to code into these more detailed models, and also to explore and document novel assumptions about the future that may require extra effort to implement, and that would be prohibitively expensive to explore through traditional planning models.

Video overview of VisionEval strengths and limitations:

<a href="http://www.youtube.com/watch?feature=player_embedded&v=-ylFbyLfhbw?start=9304
" target="_blank"><img src="Training/VE_Training_PSU_Strengths.png" 
alt="VisionEval Training HH Strengths and Limitations" width="300" height="166"" border="5" /></a>



## What does this page address?

The following _Topics of Interest_ provide more information about why and how you might want to use VisionEval, including what actions it can quantify and metrics it can report on for a region or a state.  The _Scenarios_ topic highlights how the quick runtime of VisionEval models enables evaluation of a large number of scenarios.

|Topics of Interest |  |   
| ----------- | ----------- 
| [**Strategic Modeling**](#Strategic-Modeling-with-VisionEval)| Best Practices* |
| [**Local policy actions**](#Local-Policy-Actions)| Best Practices* |
| [**Performance Metrics**](#Performance-Metrics)| Best Practices* |
| [**Scenarios**](#Scenarios)| Best Practices* |

\* We hope to provide Best Practices for these topics soon.

### Strategic Modeling with VisionEval

VisionEval is a strategic modeling system. It differs from traditional travel demand and microsimulation models principally in that it is applied earlier in the planning process, and it is used for different purposes. Rather than examining the detailed performance of specific facilities (assessing individual projects), VisionEval estimates regional and small area performance metrics that reflect overarching policy goals such as emission reduction, regional VMT, or mode share. 

Traditional travel models used for planning purposes are applied to estimate outcomes under a small number of alternate input scenarios that vary either land use (socioeconomic data) or characteristics of the transportation network (alignment, land configuration, tolls, etc.). In these models, the response to the changed inputs is estimated based on parameters typically derived from household surveys and other related data sources: that is, the behavior in the model is presumed to be what we see today. Even though such models are often behaviorally complex (e.g. activity-based models), the effort required to assess many alternative scenarios is often prohibitive, and because such models are built using complex estimation procedures rooted in detailed data about existing behavior, it can be technically difficult or impossible to reliably encode possible future shifts in behavior, or to explore alternative possible future behaviors.

VisionEval is typically set up to run many scenarios that explore a broad set of alternative policies and investment priorities that may result from a variety of possible categories of policy and project interventions, or from a range of possible future conditions (strong or weak economic growth, demographics that shift at different rates), or from uncertain deployment of new technologies such as app-based ridesharing (Transportation Network Companies or TNCs).

A full application of VisionEval may examine hundreds or even thousands of permutations of inputs representing many possible future outcomes. The outputs allow planners and decision-makers to explore the outcomes of each scenario compared to the others. so they can visualize and discuss the relative impact and cross-influences, as well as the unintended consequences, of factors represented across the scenarios. VisionEval allows planners to assess alternative assumptions about uncertain phenomena such as AV deployment, it is a very effective tool for identifying risks and opportunities, as well as for formulating effective strategic responses to new challenges for which little current data exists or for which many outcomes are possible yet none are certain. The most interesting of the resulting strategic plans can be refined with more detailed models. Based on the strategic modeling findings, uncertainties can be confidently simplified into a smaller number of scenarios to explore in detail.

Notwithstanding its typical application as a strategic model, VisionEval does allow detailed investigation of certain phenomena such as fleet composition and vehicle ownership in relation to Greenhouse Gas Analysis.  It also is unique in its ability to explore budget constraints on travel.  Its simulation of individual households enables it to assess policies that would be difficult or impossible to model successfully with traditional models. 

| Base Concept |  |  |  |  |
| ------ | ----------- | ----------- | ----------- | ----------- |
| **Household Synthesis & Land Use** | [Concepts](#1-household-synthesis--land-use) | [Definitions]()| [Inputs](https://github.com/VisionEval/VisionEval/wiki/VE-Inputs-by-Concept--UNDER-CONSTRUCTION#1-inputs----household-synthesis)| [Best Practices]() |
| **Household Multi-modal Travel** | [Concepts](#2-household-multi-modal-travel) | Definitions | Inputs | Best Practices |
| **Vehicles, Fuels & Emissions** | [Concepts](#3-vehicles--fuels--emissions) | Definitions | Inputs | Best Practices |

|Adjustments |  |  | 
| ----------- | ----------- | ----------- |
| **Congestion** | [Concepts](#4-congestion-adjustment) | Definitions | Inputs | Best Practices |
| **Household Costs & Budgets** | [Concepts](#5-household-costs--budgets-adjustment) | Definitions | Inputs | Best Practices |

| |  |  | 
| ----------- | ----------- | ----------- |
| **Processing & Validation** | [Concepts](#9-Validation) | Best Practices |

Each Concept is explored below with details and links to more detail.  The concepts are illustrative for the purpose of understanding core methods in VisionEval, but do not directly follow the order of operations within the code.

<!-- 
==FUTURE: [add graphics such slide 4 & 12 of [April2019 VE Training Slides](https://github.com/VisionEval/VisionEval/wiki/VERSPM-Training/VE-RSPM_Training_Draft_Slides_3-15-19.pdf), possibly modified to better match organizational structure above?] 
-->

# Local Policy Actions
The table below identifies the inputs by category, consistent with [VE-RSPM inputs by geo](https://github.com/VisionEval/VisionEval/wiki/VERSPM-Training/VE-State_Inputs_by_Geo.pdf). A comparison to [VE-State inputs by geo]() shows that only the LandUse and the BZone inputs signficantly differ from those below. 
[More inputs]() provides more description of these inputs by concept, and links to the input spec. 

<!-- 
==FUTURE:  My idea here is to describe all policy action inputs in one place. Do we need a next layer down wiki page? Also check that this matches "Categories" of [filesummary XLS](https://github.com/VisionEval/VisionEval/wiki/VERSPM-Training/VE-RSPM_File_Summary_20190226.xlsx) 
-->
 
**Category - Input Description (geography)**

Demographics (Azone)
* Population by age (HH & non-institutional Group Quarters)
* Average Household size, %1-person households
* Licensure drivers rate (optional)
* Average Per Capita Income

LandUse (Bzone)
* Employment by type (Total, Retail, Service)
* Dwelling Units by type (SF, MF);
* Income Quartiles (for allocating households to DUs)
* Share of households in Urban Mixed Use areas (optional)
* Built Form Ds (Design & Transit)
* Acres, Centroid Lat-Lon

Actions
* Road lane-miles (freeways, arterials) (Marea)
* Transit Service (service miles by transit mode) (Marea)
* Car Service costs, substitutability & access time (Azone)
* Short Trips SOV Diversion (bike, personal electrics, etc.) (Azone)
* ITS-Operations (Ramp metering, Incident response, (Marea)
* ITS-Speed smoothing (Freeway ATM, Art Signal optimization) (Marea)
* VMT covered by Drivers in Eco-Drive programs (Marea)
* EV Charging infrastructure (residential) (Azone)

Pricing
* Fuel & electricity costs (Azone)
* Road Cost Recovery – Registration Fee, gas taxes, VMT fee (Azone)
* Carbon Pricing (social cost recovery) (Region)
* Congestion Fees (Marea)
* PAYD insurance participation (Azone)

Vehicle, Fuels, & Emissions
* Electricity Carbon Intensity (Azone)
* Fuel Carbon Intensity (composites by vehicle group) (Region)
* LDV-HH % Light Trucks (stock) (Azone)
* LDV-HH Vehicle Age average (Azone)
* LDV CarService , veh mix (stock) (Region)
* Transit vehicles & fuels mix (Marea)
* LDV CommService vehicle mix, %Light Trucks (stock) (Region)
* Hvy Truck veh mix (stock) (Region)

# Performance Metrics
The following table summarizes one of many possible sets of VE-RSPM standard output metrics summarized at the region level. 

**Topic Area - Standard VE output metric**

Mobility
* Daily VMT per capita
* Annual walk trips per capita
* Daily Bike trips per capita

Economy
* Annual all vehicle delay per capita (hours)
* Daily household parking costs
* Annual HH vehicle operating cost (fuel, taxes, parking)
* Annual HH ownerhsip costs (depreciation, vehicle maintenance, tires, finance charge, insurance, registration)

Land Use
* Residents liming in mixed use areas
* Housing type (SF: MF)

Environmental
* Annual GHG emissions per capita
* HH vehicle GHG/mile
* Commercial vehicle GHG/mile
* Transit Vehicle GHG/mile

Energy
* Annual all vehicle fuel consuption per capita (gallons)
* Average all vehicle fuel efficiency (net miles per gallon)
* Annual external social costs per households (total/% paid)

<!-- 
_Specific list of metrics under each category above could correspond to standard CSV/GUI outputs we are working on. ODOT outputs use classification above, like in [RV Strategic Assessment Report](https://www.rvmpo.org/images/studies/2015-strategic-assessment/Strategic_Asessment_Final_Report.pdf)  (Table 2 basic scenarios & appendix Table 3C for selected unidimensional multiruns)._
-->

# Scenarios
A key value of VisionEval is how it faciliates running many scenarios or possible futures.  In practices, the user typically starts by setting up the model with a reference scenario, best estimate of future conditions.  The model can be validated at this point.

This Reference set-up then serves as a pivot point for manual or automated scenario testing.  Typically that includes a mix of the following, reflecting “What if” type questions.
• Sensitivity Tests (manual)
  One-at-a-time, change single “category” of inputs
• Combination Scenarios (automated)
  All combinations of “categories”
  Feeds the VEScenarioViewer

Note that the number of combinations scenarios grows quickly, in a multiplicative manner.  For instance all combinations of 3 levels each of land use transit, bike, parking, and TDM policies and 3 fuel price scenarios would result in 243 scenarios (3x3x3x3x3). For this reason, "categories" are often used that combine multiple inputs. Automated processes aid in the set-up and running of these scenarios, and the VE ScenarioViewer can help in exploring and validating such a large number of scenarios.

<!-- 
(household synthesis run in all runs), 
-->
 
# 1. Household Synthesis & Land Use

One of the strengths of VisionEval is the rich detail on individual households. This allows for household specific policies, travel behavior can respond to specific household costs and attributes, and outputs can be mined for differences by population groups.  The approach of building on a synthesized set of each household borrows from the most recent activity based travel demand models. 
 
VisionEval takes user input statewide population by [`age group`](), assembles them into households with demographic attributes ([`lifecycle`](), [`per capita income`]()) and allocates them to BZone-level [`dwelling units`]() inputs. Separately BZones are attributed with employment and land use attributes ([`location type`](), [`built form ‘D’ values`](), [`mixed use`](), [`employment by type`]()).  Household members are identified as workers and/or drivers and number of household vehicles are estimated. Each home and work location is tied to a specific Bzone with its associated attributes.

Policies are added that apply to each Bzone and thus to households via their assigned home and work location Bzone:
  * Parking restrictions (work and nonwork) 
  * [`Travel Demand Management`]() programs (home and work-based)
  * [`CarService`]() program availability 

The following sections describe each module that contributes to this concept.

Video overview of Household Synthesis and Land Use:

<a href="http://www.youtube.com/watch?feature=player_embedded&v=-ylFbyLfhbw?start=5371
" target="_blank"><img src="Training/VE_Training_PSU_HHSynthesis.png" 
alt="VisionEval Training Household Synthesis and Land use" width="300" height="166"" border="5" /></a>

FOR MORE INFORMATION:
[definitions](https://github.com/VisionEval/VisionEval/wiki/VE-Definitions---UNDER-CONSTRUCTION#definitions), 
[inputs](https://github.com/VisionEval/VisionEval/wiki/VE-Inputs-by-Concept--UNDER-CONSTRUCTION#1-inputs----household-synthesis), [best practices](https://github.com/VisionEval/VisionEval/wiki/VE-Best-Practices-UNDER-CONSTRUCTION), 
[HouseholdsTutorials](https://github.com/gregorbj/VisionEval/blob/master/sources/modules/VESimHouseholds/inst/module_docs/CreateHouseholds.md),  [HouseholdsTrainingNotes](https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#31-createhouseholds-module)

### **Synthesize Households**

_Customize PUMS Dataset_. MUST BE DONE BEFORE RUNNING A MODEL. Prepares a household dataset from [`Census PUMS`]() for the local area. The default data in the VESimHousehold package is for Oregon. PUMs data for other regions may be used instead, rebuilding the package to reflect Census households for the region of interest.
<!-- 
_Load NHTS2001 Dataset_. RUNS BEFORE MODEL RUN STARTS. Prepares a household dataset from [`2001 National Household Travel Survey`]() public use datasets for the local area. Used in estimating household VMT, Vehicle trips, policies that require trip length distributions ([`Travel Demand Management`]() and [`Short trip diversion`]()), [`urban mixed use`]() classification, and vehicle age.
-->

[_Create Households_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#31-createhouseholds-module>). PUMS-identified types of sample households are expanded to meet user control totals and other demographic inputs. [`Census PUMS`]() (public use micro-sample) data provide probabilities that a person in one of the 6 [`age groups`]() would be found in each of hundreds of household types.
   * [`Regular households`](): the module uses a matrix balancing process to allocate persons by age to each of the PUMS household types, in a way that matches input control totals and optional constraints. 
   * [`Non-institutional group quarters`]() households are simulated as single-person households.

[_Predict Workers_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#32-predictworkers-module>). The number of workers by [`age group`]() within each simulated household is predicted using [`Census PUMS`]() probabilities.

[_Assign LifeCyle_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#33-assignlifecycle-module>). Categorizes households into 6 [`lifecycle categories`]() given household age mix and employment status.

[_Predict Income_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#34-predictincome-module>). The annual income for each simulated household is predicted as a function of the household's worker count by age group, the average [`per capita income`]() where the household resides(AZone), and interactions between neighborhood income and age (all and seniors) . The models are estimated with [`Census PUMS`]() data.   

### **Household Drivers and Autos**
[_Assign Drivers_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#61-assigndrivers-module>). 
Assigns drivers by [`age group`]() to each household as a function of the numbers of persons and workers by age group, the household income, land use characteristics, and transit availability. [`Metropolitan areas`]() are also sensitive to transit service level and [`urban mixed use`]() home location. Optional restriction on drivers by age group, can be used in calibration or to address trends such as lower millennial [`licensure rates`]()].

[_Assign Vehicle Ownership_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#62-assignvehicleownership-module>).
Determines the number of vehicles owned or leased by each household as a function of household characteristics, land use characteristics, and transportation system characteristics. Households in [`metropolitan areas`]() are also sensitive to [`transit service level`]() and [`urban mixed use`]() home location.  First predicts no vehicle households, and then the number of vehicles owned (up to 6), if any.


### **Land Use Attributes** 

[_Calculate 4D Measures_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#44-calculate4dmeasures-module>). Several land use built form measures by Bzone are calculated:   [`Density`](), [`Diversity`](), & [`Destination`]() accessibility are calculated based on BZone population, employment, and dwelling unit datasets and [`developable land area`]() inputs. [`Design`]() is a user input.

[_Calculate Urban Mixed Use Measure_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#45-calculateurbanmixmeasure-module>). An [`urban mixed-use measure`]() for the household is calculated, based on population density of the home Bzone and [`dwelling unit type`](). The model is based on [`2001 NHTS data`](). The model iterates to match an optional input target on the share of households to locate in [`urban mixed use`]() areas.

### **Land Use-Household Linkages** 

[_Assign Location Types_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#43-assignloctypes-module>). Households are assigned to land use [`location types`](): Urban, Town, Rural. Random assignment based on the household’s [`dwelling type`]() and input proportions on the mix of dwelling types in each location type of the Bzone.

[_Predict Housing_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#41-predicthousing-module>). Land Use [`dwelling type`]()[SF, MF,GQ] are assigned to to regular and group quarter households based on the input BZone supply of dwelling units by type. Residential households also consider the relative costliness of housing within the AZone (logged ratio of the household’s income relative to the [`AZone's mean income`]()), household size, oldest age person, and the interaction of size and income ratio. 

[_Locate Employment_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#42-locateemployment-module>). The number of input jobs by Bzone and [`employment type`]() [retail, service, total] are scaled so that total jobs equals total household workers within the Marea. A worker table is developed and each worker is assigned to a work Bzone.  The assignment essentially uses a gravity-type model with tabulations of workers and jobs by Bzone (marginal controls) and distance between residence and employment Bzones (IPF seed, inverse of straight-line distances between home and all work BZone centroids).
 
### **Policy Levers** 

[_Assign Parking Restrictions_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#46-assignparkingrestrictions-module>). Households are assigned specific [`parking restrictions`]() and [`parking fees`]() for their residence, workplace(s), and other places they are likely to visit based on parking inputs by BZone ([`Metropolitan area`]() only). 
  * **Residential Parking Restrictions & Fees**. The number of free parking spaces available at the household's residence is set based on input value that identify the average residential parking spaces by [`dwelling unit type`]() in each Bzone. For household vehicles that can't be parked in a free space, a residential parking cost (part of [`auto ownership costs`]()) is identified given input parking rates for the home Bzone if any. 

<!-- 
Even residential parking restrictions have have no cost can impact ...xxx
-->

  * **Employer Parking & Fees**. Which workers pay for parking is set by inputs that define the proportion of workers facing parking fees in each Bzone. Whether their payment is part of a [`cash-out-buy-back program`](), is similarly set by input proportions by Bzone, and associated fees set by input parking rates for the work Bzone.
  * **Non-work Parking Fees**. The cost of parking for other activities such as shopping is estimated as the likelihood that a household would visit each Bzone and the [`parking fee`]() in that Bzone.  The likelihood is calculated with a gravity-type model, given the relative amount of activity in the Bzone (numbers of households by Bzone and the scaled retail and service job attractions by Bzone as marginals) and the proximity to each destination (inverse distance matrix from home Bzone seed matrix).  The average daily parking cost is a weighted average of the fee faced in each destination bzone and the likelihood of visiting that Bzone.

[_Assign Demand Management_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#47-assigndemandmanagement-module>).  Households are assigned to [`individualized marketing programs`]()  based on input participation levels within their home Bzone. Each worker in the household can also be assigned to an [`employee commute options program`]() based on input participation levels for workers within their assigned work Bzone. A simple percentage reduction in household VMT is applied based on the household's participation in one or more of these program (maximum of multiple program participation, to avoid double-counting). Worker reductions are only applied to that worker's work travel portion of overall household VMT, and summed if multiple workers in the household participate in such programs.

CAUTION:  The model assumes high-caliber TDM programs are in place that produce significant VMT savings. Inputs should reflect this. 

[_Assign CarSvc Availability_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#48-assigncarsvcavailability-module>). [`Car service level`]() is assigned to each household based on the input car service coverage for where the household resides (Bzone). High Car Service availability can have an impact on [`auto ownership costs`]() (which affects number of autos owned by the household), and [`auto operating cost`]() [Concept #5](#5-household-costs--budgets).


# 2. Household Multi-modal Travel 
Travel of various modes by households (vehicle, transit, bike, and walk modes) is estimated as a simple function of the rich demographic and land use attributes of the household [see Concept #1](#1-household-synthesis--land-use). In [`metropolitan areas`](), travel is also influenced by inputs on transport supply on a per capita basis, i.e., available [`roadway capacity`]() and [`bus-equivalent transit service`]() levels. Compared to traditional travel models that build up trip purpose and Origin-Destinations of trips tied to network, VisionEval uses simple regression equations that directly estimate trips and miles by mode (linked by average trip lengths). 

After adjusting VMT for household' budget limitations [Concept #5](#5-household-costs--budgets), household VMT is further adjusted for household participation in TDM (home & work-based) and [`short trip SOV diversion`](), before calculating household trips for all modes. The household's bike miles are also adjusted to reflect SOV diversion input. 

The following sections describe each module that contributes to this concept.  
The modules are performed in this sequence, including budget adjustments in [Concept#5](#5-household-costs--budgets): (1) CalculateHouseholdDvmt with adj (cashout, payd, carSvc)  (2) CalculateVehicleOperatingCost (3) Adjust it to fit within BudgetHouseholdDvmt (4) ApplyDvmtReductions due to TDM/IIMP and Short Trips SOV Diversion. (5) 'CalculateVehicleTrips' and 'CalculateAltModeTrips'.

Video overview of multi-modal travel:

<a href="http://www.youtube.com/watch?feature=player_embedded&v=-ylFbyLfhbw?start=5927
" target="_blank"><img src="Training/VE_Training_PSU_HHMulti-Modal.png" 
alt="VisionEval Training Household Multi-modal travel" width="300" height="166"" border="5" /></a>


FOR MORE INFORMATION:
[definitions](https://github.com/VisionEval/VisionEval/wiki/VE-Definitions---UNDER-CONSTRUCTION#definitions), 
[inputs](https://github.com/VisionEval/VisionEval/wiki/VE-Inputs-by-Concept--UNDER-CONSTRUCTION#1-inputs----household-synthesis), [best practices](https://github.com/VisionEval/VisionEval/wiki/VE-Best-Practices-UNDER-CONSTRUCTION), [Tutorials](),or [TrainingNotes]()

### **Transport Supply (Metropolitan areas only)**
[_Assign Transit Service_](https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#51-assigntransitservice-module).
In [`Metropolitan areas`](), transit service levels are input.  to the [`metropolitan area`]() and neighborhoods (Bzones). MArea-wide annual revenue-miles (i.e. transit miles in revenue service) by [`8 transit service modes`]() are read from inputs. A bzone-level [`Transit D`]() attribute establishes metropolitan household's access to transit (not yet work access), based on inputs on relative transit accessibility. Using factors derived from the National Transit Database (NTD), input annual [`transit service miles`]() of each of the [`8 transit mode`]() are converted to [`bus-equivalent-miles`]() by [`3 transit vehicle types`]() (van, bus, and rail). Computes the relative [`transit supply`](), bus-equivalent service-miles per capita.

[_Assign Road Miles_](https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#52-assignroadmiles-module). Stores input on the numbers of freeway lane-miles and arterial lane-miles by [`Metropolitan area`]() and year. Computes the relative [`roadway supply`](), arterial and freeway lane-miles per capita.

### **Household Vehicle Travel**
[_Calculate Household Dvmt_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#71-calculatehouseholddvmt-module>). 
Household average daily vehicle miles traveled (VMT) is estimated as a function of household characteristics(income, workers, kids, drivers), vehicle ownership, and attributes of the neighborhood (population density) and [`metropolitan area`]() ([`urban mixed-use`](), [`transit service level`](), [`road lane-miles`]()) where the household resides. It also calculates household VMT percentiles which are used by other modules to calculate whether a household is likely to own an electric vehicle (EV) and to calculate the proportions of plug-in hybrid electric vehicles (PHEV) VMT powered by electricity. First,  households with no VMT on the travel day are identified. Then VMT is estimated for those that travel. Average and VMT quantiles are estimated to reflect day-to-day variance that helps identify whether an EV vehicle is feasible for this households typical travel. Uses [`NHTS2001`]() dataset.

[_CalculateVehicleTrips_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#73-calculatevehicletrips-module>)
This module calculates average daily vehicle trips for households consistent with the household VMT. Average length of household vehicle trips is estimated as a function of household characteristics (drivers/non-driers, income), vehicle ownership ([`auto sufficiency`]()), and attributes of the neighborhood (population density) and [`metropolitan area`]() ([`urban mixed-use`](), [`freeway lane-miles`]()) where the household resides, and interactions among these variables.  The average trip length is divided into the average household VMT to get an estimate of average number of daily vehicle trips. 

### **Household Non-vehicle Travel**

[_Calculate AltMode Trips_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#72-calculatealtmodetrips-module>).
This module calculates household transit trips, walk trips, and bike trips. The models are sensitive to household VMT so they are run after all household VMT adjustments (e.g. to account for cost on household VMT) are made. Twelve models estimate trips for the 3 modes in [`metropolitan`]() and non-metropolitan areas, in 2-steps each. The first step determines whether a household has any altmode trips and the second part determines the number of trips.  All of the models include terms for household characteristics (size, income, age mix) and the household's overall VMT.  Neighborhood factors (population density) factors into all but the bike trip models. For households in metropolitan areas [`transit service level`]() has an impact as well, with transit ridership also sensitive to when residents live in [`urban mixed-use`]() neighborhoods.

### **Household Travel Policy Adjustment**

[_Divert Sov Travel_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#74-divertsovtravel-module>).
Household single-occupant vehicle (SOV) travel is reduced to achieve bike and micro-transportation input policy goals, i.e., for diverting a portion of SOV travel within a 20-mile tour distance (round trip distance). This allows evaluating the potential for light-weight vehicles (e.g. bicycles, electric bikes, electric scooters) and infrastructure to support their use, in reducing SOV travel.  First, he amount of the household's VMT that occurs in SOV tours having round trip distances of 20 miles or less is estimated. Then the average trip length within those tours is estimated. Both models are sensitive to household characteristics(drivers, income, kids), vehicle ownership ([`auto sufficiency`]()), and attributes of the neighborhood (population density, dwelling type) and [`metropolitan area`]() ([`urban mixed-use`](), [`freeway lane-miles`]()) where the household resides, and the household's overall VMT.  Both models have multiple stages, including stochastic simulations to capture day-to-day variations.  

The diversion of these short trips is assumed to only apply in urban and town [`location types`]().  The VMT reductions are allocated to households as a function of the household's SOV VMT and (the inverse of) SOV trip length. In other words, it is assumed that households having more qualifying SOV travel and households having shorter SOV trips will be more likely to divert SOV travel to bicycle-like modes. The estimates of the household's share of diverted VMT, average trip length of diverted VMT are applied elsewhere to reduce DMVT and increase bike trips.  Zero vehicle households are not allowed to divert SOV travel. [`Census PUMS data`]() is used to estimate the models.  

[_Apply Dvmt Reductions_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#75-applydvmtreductions-module>). 
Each household's VMT is adjusted for their [`Travel Demand Management program(s`)]() participation. if any, as well as input from metropolitan-area [`Short Trips SOV diversion`]() goals. The SOV diversion also increases bike trips (diverted SOV VMT divided by SOV average trip length).

# 3. Vehicles & Fuels & Emissions

Identifying [`powertrains`]() and fuels, and associated emissions for all modeled [`vehicle groups`]() includes some of the most complex datasets used in VisionEval. To simplify for the user, default datasets are included in the downloaded package, having been already processed when the package was built. The user can use these defaults as is, or adjust a constrained set of vehicle, fuel, and emission inputs to represent alternative scenarios. Over time, alternative packages are anticipated to be developed representing different default datasets or policy options. For example, one package may represent a base scenario of federal vehicle, fuel, and emission standards, while another package represents the California zero-emissions vehicle (ZEV) rules and low carbon fue home location's [`CarService level`](). Attributes of each vehicle are then estimated. Using estimates of [`vehicle type`]() and [`vehicle age`]() the model looks in the correct household vehicle sales table, to determine the probability of each powertrain in that sales year, along with its associated [`fuel efficiency`](), etc.  Each household vehicle is assigned attributes consistent with these probabilities. Some EVs are replaced by PHEVs if household VMT and residential charging limitations exist.  

The [`powertrain`]() mix of non-household vehicle groups - car service, commercial service, transit, and heavy trucks --  is applied to VMT (rather than individual vehicles) in the scenario year (rather than sales year).  There is some input adjustment for average vehicle age and commercial vehicle [`vehicle type`]() share.

Fuels for each vehicle groups can rely on the package defaults, or use one of two input options.  The user can either provide a [`composite carbon intensity`]() representing all gallons of fuel used for that vehicle group, or provide fuel mix shares (base fuel mix, biofuel blend proportions), combined with package default [`lifecycle (well-to-wheels) carbon intensity`]() for the individual fuels.  The resulting carbon intensity per gallon are applied to gallons generated from VMT and vehicle fuel efficiency assumptions. [Concept #4](#4-congestion) adjusts fuel efficiency due to reduced speeds from congestion as well as [`ITS-Operational`]() programs, including [`Speed-Smoothing`], and [`EcoDrive`]() programs.

The table below summarizes the vehicle and fuel options available within VisionEval.
### **Powertrain and Fuels - Available Options by Vehicle Group** 

|Vehicle Group|Vehicle Types|Powertrain Options|Veh Input Adjustments|Fuel Options|
|-----------|--------|---------------------|----------|----------|
|Household Vehicles|automobile, light truck|ICE, HEV, EV, PHEV|(default veh mix), age, %LtTrk|gas/ethanol, diesel/biodiesel, CNG/RNG|
|Car Service VMT|automobile, light truck|ICE, HEV, EV|veh mix, age (HH %LtTrk)|gas/ethanol, diesel/biodiesel, CNG/RNG|
|Commercial Service VMT|automobile, light truck|ICE, HEV, EV|veh mix, age, %LtTrk|gas/ethanol, diesel/biodiesel, CNG/RNG|
|Heavy Truck VMT|heavy truck|ICE, HEV, EV|veh mix|gas/ethanol, diesel/biodiesel, CNG/LNG|
|Public Transit VMT|van, bus, rail|ICE, HEV, EV|veh mix|gas/ethanol, diesel/biodiesel, CNG/RNG|

<!-- 
==FUTURE [Add conceptual discussion of input options(see [VE Training Slides](https://github.com/VisionEval/VisionEval/wiki/VERSPM-Training/VE-RSPM_Training_Draft_Slides_3-15-19.pdf), slide 32)
-->

Note:  Individual vehicles are modeled for households, based on sales year default datasets and age of the owned vehicle. Other groups' vehicle and fuel attributes apply to VMT in the scenario modeled year.  As a result, PHEVs don't exist other than household vehicles, instead PHEVs are represented as miles driven in HEVs and miles in EVs.

The following sections describe each module that contributes to this concept.

Video overview of Vehicles, Fuels, and Emissions

<a href="http://www.youtube.com/watch?feature=player_embedded&v=-ylFbyLfhbw?start=6747
" target="_blank"><img src="Training/VE_Training_PSU_Vehicles.png" 
alt="VisionEval Training Vehicles, Fuels, and Emissions" width="300" height="166"" border="5" /></a>


FOR MORE INFORMATION:
[definitions](https://github.com/VisionEval/VisionEval/wiki/VE-Definitions---UNDER-CONSTRUCTION#definitions), 
[inputs](https://github.com/VisionEval/VisionEval/wiki/VE-Inputs-by-Concept--UNDER-CONSTRUCTION#1-inputs----household-synthesis), [best practices](https://github.com/VisionEval/VisionEval/wiki/VE-Best-Practices-UNDER-CONSTRUCTION), 
[CongestionTutorials](), [CongestionTrainingNotes](https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#6-vehouseholdvehicles-package)

### **Household Vehicle Table**
[_Create Vehicle Table_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#64-createvehicletable>).
Creates a [`vehicle table`]() with a record for every vehicle owned by the household, and additional vehicle records are added to reach the household’s number of driving age persons. Each vehicle record is populated with household ID and geography fields (azone, marea) and [`time-to-access vehicle`]() attributes. Each vehicle record is either “own” or (worker without a vehicle) assigned access to a [`Car Service level`](), depending upon coverage in the household’s home Azone.

[_Assign Vehicle Type_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#63-assignvehicletype>).
Identifies how many household vehicles are light trucks and how many are automobile as a function of number of vehicles, person-to-vehicle and vehicle-to-driver ratios, number of children, [`dwelling unit type`](), income, density, and [`urban mixed use`]() (in [`metropolitan areas`]()).

### **Powertrains And Fuels Defaults.**
[_Load Default Values_](<https://github.com/gregorbj/A`rchive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#81-loaddefaultvalues>). RUNS BEFORE MODEL RUN STARTS. This script reads in and processes the default [`powertrains`]() and fuels files in the package and creates datasets used by other modules to compute fuel consumption, electricity consumption, and via fuel and electricity [`carbon intensity`](), emissions from vehicle travel.

[_Initialize_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#82-initialize-module>).  RUN AUTOMATICALLY BY VISIONEVAL WHEN THE MODEL IS INITIALIZED. Optional user-supplied vehicle and fuel input files, if any, are processed (including input data checks). When available, modules that compute carbon intensities of vehicle travel will use the user-supplied data instead of the package default datasets.

### **Assign Household Powertrains And Fuels.**
[_Assign Vehicle Age_](<hhttps://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#65-assignvehicleage>).
Assigns vehicle ages to each household vehicle and [`Car Service`]() vehicle used by the household as a function of the [`vehicle type`]() (household vehicles only), household income, and assumed mean vehicle age by vehicle type and Azone. The age model starts with an observed [`(NHTS2001)`]() vehicle age distribution and relationship between vehicle age and income. Adjustments, based on user average vehicle age inputs (household by vehicle type, car service overall). 

[_Assign Household Vehicle Powertrain_](https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#84-assignhhvehiclepowertrain-module>).  This module assigns a [`powertrain`]() type to each household vehicle.  The age of each vehicle is used with default tables by [`Vehicle Type`]() that identify the powertrain mix of vehicles sold in each sales year. Other default tables identify  vehicle characteristics tied to powertrain, including: battery range, [`fuel efficiency`](), and [`emissions rate`]() . Assignments of EVs may be changed to PHEVs if the battery range is not compatible with estimated day-to-day trip lengths, or the home dwelling lacks vehicle charging availability.

[_Calculate Carbon Intensity_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#83-calculatecarbonintensity-module>). This module calculates the average [`carbon intensity`]() of fuels (grams CO2e per megajoule) by [`vehicle group`]() and if applicable, [`vehicle type`](). Average fuel carbon intensities for [`transit vehicle modes`]() are calculated by [`Metropolitan area`](), other vehicles are calculated for the entire model region. The module also reads the input average [`carbon intensity`]() of electricity at the Azone level.

### **Assign Non-Household Powertrains And Fuels.**
[_Calculate Transit Energy And Emissions_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#911-calculateptranenergyandemissions-module>). This module calculates the energy consumption and carbon emissions from transit vehicles in urbanized areas. Assumptions (package default or user input) on[`powertrain`]() mix and fuels for three [`transit vehicle types`]() by [`Metropolitan area`](), are applied to associated Metropolitan area [`transit service miles`]() for these types [Concept#3]. Assumptions (package default or user input) on average [`carbon intensity`]() of fuel and electricity by [`transit vehicle types`]() are then applied to Metropolitan area fuel and electricity usage across types to calculate carbon emissions.

[_Calculate Commercial Energy And Emissions_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#910-calculatecomenergyandemissions-module>). The energy consumption and carbon emissions of [`heavy trucks`]() and [`commercial service`]() VMT (no vehicles) are calculated by on-road (not sales) year. VMT shares of Commercial Service [`powertrains`]() by [`vehicle type`]() and [`Heavy truck`]() powertrains are calculated (package default or user input). Any [`fuel efficiency`]() (MPG and MPKWH) adjustments are then applied, due to policies ([`ecodriving`](), [`ITS speed-smoothing`]()) and/or congestion (including effects of any [`ITS-operational`]() and [`congestion fee`]() policies)[see Concept #4](#4-congestion). Ecodriving applies only to [`ICE`]() vehicles, and [`ITS-operational policies`]() and congestion apply only in [`Metropolitan area`]().  Both vary by [`powertrain`]() and for commercial vehicles, [`vehicle type`](). Combining [`fuel efficiency`]() and VMT [Concept #2](#2-household-multi-modal-travel) results in estimates of energy usage (fuel and electricity). Fuel carbon intensity for these modes is calculated by [`Metropolitan area`]() and/or region and applied to fuel and electricity usage to estimate CO2e emissions.


# 4. Congestion Adjustment 
Congestion, only calculated on [`urbanized`]() roads, a subset of [`metropolitan area`]() roads, requires estimating and combining together the VMT of all [`Vehicle Groups.`]() For non-household vehicles, baseyear VMT is calculated directly from inputs and model parameters, while future year is a function of the input [`growth basis.`]() Initial allocations of DMVT across [`road class`]() is based on input values. 

[`LDV`]() VMT is allowed to re-allocate between freeways and arterials to balance demand (VMT) and roadway supply (lane-miles) through a generalized cost framework (including roadway speed and congestion fees, if any). Roadway supply (i.e., capacity) is adjusted by delay-reducing [`ITS-operations policies.`]() Based on [`fuel-speed curves`]() by [`powertrain`](), the resulting congested speeds impact vehicle [`fuel-efficiency.`]() Further adjustments are applied to reflect any [`ITS-speed smoothing`]() and [`eco-drive`]() programs that may not affect delay but reduce acceleration and deceleration with associated impacts on fuel efficiency.  xxxNo fuel efficiency adjustments for congestion or policies are made to non-urban roadway VMT.  The delays faced by each household and associated fuel economy impacts are applied to each individual household's VMT and vehicles. Resulting overall average speeds, delays, and DMVT proportions, by [`road class`]() at each [`congestion level`]() on urbanized and other roads are also tabulated along with the resulting average per mile [`congestion fees`]() paid, if any, and overall [`vehicle hours of delay (VHD)`] by [`vehicle group`]().

<!-- 
==FUTURE DAN add congestion model figure from ([VE Training Slides](https://github.com/VisionEval/VisionEval/wiki/VERSPM-Training/VE-RSPM_Training_Draft_Slides_3-15-19.pdf), slide 33)
-->

Video overview of congestion adjustment:

<a href="http://www.youtube.com/watch?feature=player_embedded&v=-ylFbyLfhbw?start=4690
" target="_blank"><img src="Training/VE_Training_PSU_Congestion.png" 
alt="VisionEval Training Adjust for Congestion" width="300" height="166"" border="5" /></a>

FOR MORE INFORMATION:
[definitions](https://github.com/VisionEval/VisionEval/wiki/VE-Definitions---UNDER-CONSTRUCTION#definitions), 
[inputs](https://github.com/VisionEval/VisionEval/wiki/VE-Inputs-by-Concept--UNDER-CONSTRUCTION#1-inputs----household-synthesis), [best practices](https://github.com/VisionEval/VisionEval/wiki/VE-Best-Practices-UNDER-CONSTRUCTION), 
[Tutorials](),[TrainingNotes]()

### **Initialize Roadway Conditions**

[_Load Default Road VMT Values_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#91-loaddefaultroadVMTvalues>). RUNS BEFORE MODEL RUN STARTS. Baseyear roadway VMT  is processed. This includes [`LDV`]() & [`Heavy Truck`]() VMT by state and urbanized area as well as VMT proportions by urbanized area, [`vehicle group`]()(LDV, Heavy truck, bus), and [`road class`]() (freeway, arterial, other). The user can either provide direct inputs for these values or specify a state and/or urbanized area and the model will use default data from the [`20xxx USDOT Highway Statistics`](<https://github.com/VisionEval/VisionEval/tree/master/sources/modules/VETravelPerformance/inst/extdata/sources>), where available. 

[_Initialize_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#92-initialize-module>). RUN AUTOMATICALLY BY VISIONEVAL WHEN THE MODEL IS INITIALIZED. User inputs used by several modules are read and checked (many with several valid options, proportions sum to 1, consistency, congestion fees increase with congestion level). Some of these values are optional, using default data where not specified. This includes various assumptions on baseyear VMT within both [`urbanized area`]() and the full model region, by [`vehicle group`](); allocation among [`road class`](); [`growth basis`]() assumptions for [`freight vehicle groups`](). It also checks inputs on [`ITS-operational policies`]() and [`eco-driving programs`](), including any user-specified [`'other ops'`]() programs, and [`congestion fees`]() (by road class and [`congestion level`]()) 

[_Calculate Road VMT_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#93-calculateroadVMT-module>). Adds together [`metropolitan area`]() VMT of all [`vehicle groups`]() (Households, CarService, Commercial Service, Heavy Truck, Transit) and allocates it across [`road class`]()(freeway, arterial, other) limiting it to [`urbanized area`]() roadways for use in congestion calculations. To do so, several factors are established in the baseyear.  One uses the input [`growth basis`]() (population, income, household VMT) to estimate future year [`freight vehicle group`]()  (Commercial service and heavy truck) VMT (using input baseyear VMT values by region and marea, if provided, model-estimates otherwise).  A second baseyear factor identifies the urban and non-urban allocation of VMT from [`metropolitan area`]() households and related commercial service vehicles.  For Heavy Trucks VMT, an input specifies the proportion of VMT on urbanized roads while transit VMT (of all [`Transit service modes`]()) is assumed to only occur on urbanized roads. Baseyear allocations of urban VMT by [`vehicle group`]() among [`road classes`]() are based on input shares, subject to adjustment during subsequent congestion calculations.  Finally, to assess delay faced by each household and associated fuel efficiency impacts, each individual household's VMT is split between miles on urbanized and other road miles.

### **Congestion Model & Adjustments**

[_Calculate Road Performance_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#94-calculateroadperformance-module>). [`Congestion level`]() by [`road class`]() and the associated amounts of VMT are iteratively estimated. [`LDV`]() VMT is allowed to re-allocate between freeways and arterials to balance demand and roadway supply (lane-miles) through a generalized cost framework (including roadway speed and congestion fees, if any and an estimated baseyear urbanized area [`lambda parameter`]() based on the area's population and freeway-arterial lane-mile ratio). DMVT allocation at different aggregate demand-supply ratios relies on data from the [`2009 Urban Mobility Study (UMS)`]() for 90 urbanized areas, where the model chooses the 5-10 cities with most similiar congestion ratios. 

The supply calculation considers the delay-reduction effects of deploying urban area [`ITS-operations programs`]() (freeway ramp metering, freeway incident management, arterial signal coordination, arterial access control or user-defined [`'other ops'`]() programs. The standard ITS-operations program impacts are based on research ([Bigazzi and Clifton, Task 2 Report, 2011](https://github.com/VisionEval/VisionEval/tree/master/sources/modules/VETravelPerformance/inst/extdata/sources)).  Non-urban speeds are also calculated, using a simple ratio of rural-to-urban travel volumes.  

The resulting average speeds, delay and DMVT proportions, by [`road class`]() at each [`congestion level`]() on urbanized and other Metropolitan area roads are calculated; as is the resulting average per mile [`congestion fees`]() paid, if any, and overall [`VHD`] by [`vehicle group`]().

[_Calculate Mpg Mpkwh Adjustments_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#95-calculatempgmpkwhadjustments-module>). Adjustments to [`fuel efficiency`]() (MPG and MPKwhr) for all [`Vehicle Groups`]() resulting from traffic congestion, [`congestion fees`](), [`ITS-speed smoothing`]() (i.e. active traffic management which reduces speed variation), and [`eco-driving`]() are calculated. The [`fuel-speed curves`]() vary by [`road class`](), [`congestion powertrains`]() (LdIce, LdHev, LdEv, HdIce) and, where applicable [`vehicle type`](), relative to reference speeds by [`road class`](). The adjustments are based on drive-cycle level simulation research ([Bigazzi and Clifton, Task 1 Report, 2011](https://github.com/VisionEval/VisionEval/tree/master/sources/modules/VETravelPerformance/inst/extdata/sources)).

Note:  No adjustments are made for [`ITS policies`]() (standard and speed smoothing policies) or [`eco-drive`]() programs on 'other' road classes (non-freeway or arterials) and non-urbanized roads, which are assumed to be uncongested. 

[_Adjust Household Vehicle MPg Mpkwh_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#96-adjusthhvehiclempgmpkwh-module>). Implements the [`fuel efficiency`]() (MPG and MPKwh) adjustments of household vehicles (including Car Service VMT), reflecting the effects of [`congestion`](), [`congestion fees`](), [`ITS-speed smoothing`](), and [`eco-driving`]() that were calculated elsewhere. These adjustments vary by vehicle [`powertrain`](), [`vehicle type`](), and the proportion of the household's travel that is driven on urban and non-urban[xxxsame as rural?] roads within the [`metropolitan area`](). Joint effects are calculated as the product of congestion speed effects and the maximum of implemented speed-smoothing policies (eco-driving & ITS-speed smoothing).

# 5. Household Costs & Budgets Adjustment

Two adjustments are made in response to household budgets.
[`Auto ownership costs`]() are calculated and an adjustment is made to the number of household owned autos if the costs are less than switching to a 'High' level [`Car Service`](), where available (subject to input limits on [`Car Service substitutability`]()). [`Vehicle ownership costs`]() include [`financing, depreciation, insurance`]() (unless in [`PAYD program`]()), [`annual registration fees`](), and [`residential parking fees`]().

Additionally, in order to respond to pricing policies and energy costs, VisionEval imposes a budget limitation. Household VMT is constrained such that annual [`vehicle operating costs`]() must stay below a maximum share of annual household income, or budget limit.  A household-specific average annual vehicle operating costs is first calculated, including [`out-of-pocket per mile costs`]() for each household owned and Car Service vehicles used by the household, as well as time-equivalent cost ([`input access times`](), estimates of VMT  at congested speeds, and [`value-of-time`]() input). Vehicle operating costs determine the proportional split of VMT among household vehicles. Out-of-pocket costs include the energy, [`Maintenance, Repair, & Tires`], [`road use taxes`]() (including [`EV surcharge`]() and optional calculation of [`fee to fully recover road costs`]()), work/non-work [`parking`](), [`PAYD insurance`](), input share of [`carbon`]() and other [`social costs`](), as well as [`CarService fees`]() by the household. 

<!--[redundant definition?xxx]
-->

The following sections describe each module that contributes to this concept.

Video overview of costs and budgets:

<a href="http://www.youtube.com/watch?feature=player_embedded&v=-ylFbyLfhbw?start=8739
" target="_blank"><img src="Training/VE_Training_PSU_Budget.png" 
alt="VisionEval Training HH Costs and Budgets" width="300" height="166"" border="5" /></a>

FOR MORE INFORMATION:
[definitions](https://github.com/VisionEval/VisionEval/wiki/VE-Definitions---UNDER-CONSTRUCTION#definitions), 
[inputs](https://github.com/VisionEval/VisionEval/wiki/VE-Inputs-by-Concept--UNDER-CONSTRUCTION#1-inputs----household-synthesis), [best practices](https://github.com/VisionEval/VisionEval/wiki/VE-Best-Practices-UNDER-CONSTRUCTION), [Tutorials](),or [TrainingNotes]()

### **Auto Ownership Cost & Adjustment**
[_Calculate Vehicle Own Cost_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#66-calculatevehicleowncost>).
Average [`vehicle ownership costs`]() are calculated for each vehicle based on the [`vehicle type`], age, and annual VMT (financing, depreciation, and insurance), annual registration fees (flat and ad valorum),  combined with any residential [`parking fees`]() (if household exceeds free parking limits). To do so, PAYD insurance participation is assigned based on household characteristics (drivers by age, annual mileage, income, location type, vehicle type and age) and input [`PAYD insurance`]() program participation. The ownership cost is converted into an average vehicle-specific ownership cost per mile by dividing by estimated household VMT per vehicle.

NOTE:  PAYD insurance does not affect the cost of vehicle ownership when determining whether a household will substitute car services for one or more of their vehicles. It does affect the out-of-pocket operating cost used in budget limitations on household VMT.

[_Adjust Vehicle Ownership_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#67-adjustvehicleownership>).
Household vehicle ownership is adjusted based on a comparison of the cost of owning versus 'high' car service per mile rates[Concept #2](#2-household-multi-modal-travel), where available. The module identifies all household vehicles in a 'High' [`car service`]() area, where the car service mileage rate exceeds the household's estimated [`vehicle ownership cost`]() per annual household VMT. The Household's [`vehicle table`]() entry changes from 'Own' to 'HighCarSvc' for these vehicles, limited by input assumptions regarding the average likelihood that an owner would [`substitute car services`]() for a household vehicle (separate values are specified by [`Vehicle Type`]()). Other auto ownership values are also updated (insurance, total vehicles, etc.).

### **Auto Operating Cost & Adjustment**

[_Calculate Vehicle Operating Cost_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#97-calculatevehicleoperatingcost-module>).
A composite per mile cost is calculated as an [`out-of-pocket cost`]() for various household and Car Service vehicle VMT (see below), combined with cost equivalent of travel time (access time and travel time at congested speeds times [Value-of-time (VOT)`]()). Total costs result from applying this vehicle-specific cost rate to each vehicle's VMT, where VMT is split among household vehicles (including car services used by household members) as a (reciprocal) function of this vehicle-specific composite cost rate:
* **Vehicle maintenance, repair, and tire cost** [`(MRT).`]() Calculated as a function of the [`vehicle type`](), [`powertrain`]() and vehicle age based on data from the American Automobile Association (AAA) and the Bureau of Labor Statistics (BLS). 
* **Fuel and energy costs.** Calculated as energy rates time average fuel efficiency (miles per gallon or Kwhr electricity). 
* **Gas taxes.** Federal, state and local per gallon taxes to cover road costs. For Electric vehicles, an equivalent per mile cost is calculated and can be applied to some or all electric vehicles ($/gallon or EV vehicle surcharge tax).
* **Other Road Cost Recovery taxes** (i.e. VMT tax) is a user input. If the (optional) [BalanceRoadCostsAndRevenues module]() is run, an extra VMT tax is calculated that recovers household share of road costs, consistent across all model households.
* **Congestion fees.** Calcluated average congestion price ($/mile) for travel on urbanized roads in the Marea multiplied by the proportion of household travel occurring on those roads. 
* **Carbon fee** & **other social cost fees**: Carbon cost per mile is calculated as the input [`price of carbon`]() times the average household [`emissions rate`]() (grams/mile), a VMT-weighting of all vehicles in the household.  Of the [`other social costs`](), some are per gallon (non-EV vehicle miles) others per mile (regardless of [`powertrain`]()).  The full per mile costs are discounted to only reflect the input [`proportion of social cost paid by user`]().
* **Parking costs**: Daily parking costs from work parking costs (workers who pay for parking) and other parking cost (cost of parking for shopping, etc.) are summed and divided by the household DMVT. 
NOTE:  Residential parking costs are included in the vehicle ownership not per mile cost calculations. 
* **Pay-as-you-drive (PAYD) insurance**: For participating households the sum of the annual insurance cost for all the household vehicles is divided by the annual household VMT.
* **Car-service costs**: The cost of using a car service (dollars/mile) is a user input by [`car service level`]() (Low, High).

[_Balance Road Costs And Revenues_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#99-balanceroadcostsandrevenues-module>).
Optionally, an extra mileage tax ($/mile) for household vehicles needed to make up any difference in the cost of constructing, maintaining, and operating roadways and the revenues from total road cost fees including fuel, VMT, and congestion charges.  Optionally, an additional mileage fee ($/mile) on household travel is calculated that would fully pay for roadway costs attributable to household vehicle travel. The cost of existing and new freeway and arterial lane-miles by Marea is calculated from the difference in input lane-miles relative to the base year and input [`unit road costs`]() (constructing, maintaining, and operating). Reductions in lane-miles are ignored. The proportion of road costs attributable to households is set as the ratio of household VMT divided by the sum of household (including CarService), commercial service, and car-equivalent heavy truck VMT (multiply by [`PCE`]()).  Average road taxes collected per household vehicle mile are calculated as a weighted average of the average road tax per mile of each household (calculated by the 'CalculateVehicleOperatingCost' module) using the household VMT (calculated by the 'BudgetHouseholdDvmt' module) as the weight. Currently no annual fees contribute to road cost recovery. 

[_Budget Household Dvmt_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#98-budgethouseholddvmt-module>).  Household VMT is adjusted to keep within the household's [`vehicle operating cost`]() budget, based on the historic maximum proportion of income the household is willing to pay for vehicle operations. This proportions varies with income. The household's DMVT is then reduced as needed to keep annual [`vehicle operating cost`]() within that share of the household's annual income. Annual vehicle operating costs include the household's VMT times their own [`per mile vehicle costs`](), adding credits for selected annual payments (annual work parking fee if in a [`work parking cash-out-buy-back program`](), annual vehicle insurance if in a [`PAYD insurance program`](), and annual auto ownership costs if [`car service program`]() reduced auto ownership). The module relies on aggregate survey data from the U.S. Bureau of Labor Statistics (BLS) Consumer Expenditure Survey (CES) for years 2003-2015.

<!-- 
[[========DELETE BELOW HERE]]
==FUTURE:  RICK to provide top-level version for Perf measures to update above.  Detail will go on a "more" page and/or into Concepts above or their "more" pages. Set-up, Processing & Validation topics will be a separate page possibly linked to "Getting Started"
-->

# 7. Performance Metrics
VisionEval generates a large set of performance metrics at varying summary levels. Several pre-defined metrics are compiled for mobility, economic, land use, environmental, and energy categories in each model run. They can be tabulated for individual scenarios or compared to other scenarios, as well as visualized using VEGUI. 

<!--  Tara thinks this is too detail and a repeat of early concepts...is there another home?

The assumptions, data, and calculations required to compile the metrics are quite complex, and a substantially amount of the VisionEval inputs and code are devoted to this task. Default values have been compiled from a variety of sources, enabling the user to begin using VisionEval without acquiring the domain knowledge that would enable them to build the input data themselves. The assumptions and inputs can be modified by advanced users, as all of the parameters are specified as input data. It is planned that several different databases will be contributed by users and vetted by the VisionEval community, enabling a variety of different futures to be simulated.  

* CONCEPTS

The generation of performance metrics begins with the compilation of vehicle miles of travel (VMT) by vehicle type and their allocation to three roadway classes (freeways, arterials, other) at the statewide and urbanized area levels. 

The performance metrics are generated through several steps:

+ Default parameters describing how VMT (VMT) is allocated to vehicle types and roadways classes are loaded. A series of pre-defined a proportions are used, to include ratios of heavy truck VMT to population at the state level and proportions of VMT by vehicle type and road class across the state. These data were originally gleaned from the [2010 Highway Statistics](https://www.fhwa.dot.gov/policyinformation/statistics/2010/) and the Edition 31 of the Transportation Energy Data Book (TEDB). Annual [Highway Statistics updates](https://www.fhwa.dot.gov/policyinformation/statistics.cfm) are available through 2017 and the TEDB is now in [Edition 37](https://tedb.ornl.gov/), enabling advanced users to update these data if desired.
+ An extensive check of user-defined inputs is carried out to identify missing or illogical data. These range from checking assumed growth rates for truck and commercial service vehicles to completeness of the data required for vehicle powertrain and emissions calculations, allocation of demand to roadway classes and vehicle types by area type. The module used to compile the performance metrics is then initialized with these data.
+ VMT estimates are calculated based upon allocating the previously-predicted levels of travel demand to roadway classes within the simulated areas. For households the VMT results from the travel simulated for the modeled year, while heavy truck travel is calculated from the base year based upon exogenous growth factors. The heavy trucks and commercial service vehicle values are calculated based on observed proportions or can be asserted to change over time. 
+ Road performance metrics are calculated based on the VMT estimates, to include estimates of average speed and delay by roadway classes and congestion levels. The allocation is driven by distributions of these traffic properties from sources such as the [Urban Mobility Report](https://mobility.tamu.edu/umr/), which provides data specific to each metropolitan area. 
+ Adjustments are made to observed or predicted fuel and electric energy efficiencies resulting from congestion levels predicted in the previous step, as well as assumed future levels of speed smoothing and eco-driving practices. The adjustments are carried out by metropolitan area and vehicle type.
+ The vehicle operating cost (VOC) is used to allocate VMT across all vehicles in each simulated household. The average out-of-pocket costs are calculated, as well as social and enviromental costs and road use taxes. These metrics are all calculated per mile of vehicle travel. 
+ The average household VMT is adjusted to fit within household VOC budgets. If the calculated VMT exceeds the maximum amount the household is assumed to be willing to pay their VMT is reduced to fit within the budget.
+ An extra mileage tax is calculated for household vehicles needed to make up any difference in the cost of constructing, maintaining, and operating roadways and projected revenues from fuel, VMT, and congestion taxes. The costs and revenues are calculated based upon assumed rates per mile for the modeled region.
-->

The intermediate data generated during the various VisionEval module steps can be compiled as performance metrics, both in absolute and per-capita terms and at various geographies. Traditional transportation network metrics such as VMT, vehicle and person hours of travel, and total delay are easily compiled by overall or focused areas within the model. Likewise, emission estimates and fuel consumption are tabulated. These can be viewed in standard reports, but often more effectively view in the VEGUI dashboard, especially when comparing such values between scenarios. 

One Example of a set of region-wide performance metrics used by Oregon DOT follows:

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

<!--
_Specific list of metrics under each category above could correspond to standard CSV/GUI outputs we are working on. ODOT outputs use classification above, like in [RV Strategic Assessment Report](https://www.rvmpo.org/images/studies/2015-strategic-assessment/Strategic_Asessment_Final_Report.pdf)  (Table 2 basic scenarios & appendix Table 3C for selected unidimensional multiruns)._
-->

* EXPORTING DATA

Most of the data generated during a VisionEval model run can be exported (using [exporter.R](https://github.com/VisionEval/VisionEval-Dev/blob/development/sources/tools/exporter.R)) if desired for further analyses. The user can then mine and visualize the data using a variety of open source and proprietary tools.  This provides the user with considerable flexibility for creating more detailed statistics than those provided by the program. These VisionEval outputs might further serve as inputs to other models (e.g., emissions models, economic impact models) and visualization tools, and compilation of additional performance metrics.

<!-- 
Brian Gregor has an idea of how to use code input specs to identify what modules influence what other modules...much like Tara's idea below but at a more aggregate level.

_Add a matrix that maps the outputs to the "influencing variables", so people know what levers to get that outcome, and diagnostics can figure out why expected output did not occur. I've created such a [cheat sheet](https://github.com/VisionEval/VisionEval/wiki/documents/RSPM-TFLmodelVariables_May2017.pdf) for PSU multi-modal model equations (input variables for each equation), but is still too detailed (eg. equations for urban & non-urban and trips & trip length), or maybe keep detailed version for elsewhere, and less detailed version for here.  There is also the Q of how to represent secondary effects,eg. income impacts auto-ownership, which indirectly impacts bike usage. Alternatively could just discuss each topic and influencing factors in text._
-->

<!--  These seem like considerations that are too detailed for the top-level Primer
* BEST PRACTICES

Considerable work has gone into the design, estimation, and verification of the calculations and the data used for them. Most of the underlying data can be revised or replaced by advanced users, but there are otherwise few user-defined inputs or options. In a sense there are few best practices that typical users will need to consider:

+ Staying within the same data series used to build the default datasets is recommended, as it ensures that underlying methods of creating the data are consistent and well-understood. For example, the congestion estimates by metropolitan areas from the [Urban Mobility Report](https://mobility.tamu.edu/umr/) is not only consistently calculated by urban area, but also benefits from a widely accepted methodology refined over two decades of experience.
+ Users not intimately familiar with the underlying modules are encouraged to change on parameter or assumption at a time and to carefully evaluate the effects compared to previous run using the default inputs.
+ It might be tempting to zero out the social costs associated with VOC calculations under the presumption that users do not perceive or pay them. The differences between perceived out-of-pocket and full-cost accounting is important when using behavioral models, but correctly simulating user perceptions are not the point in VisionEval. Rather, an unbiased and objective analysis of future consequences of decisions and trends are desired. Thus, full-cost accounting metrics such as social costs and extra mileage taxes should simply be ignored when ranking alternatives rather than removing them from the simulation, as they are outcomes rather than factors that influence allocations or other modules within the model. 
-->

# 9. Validation

Setting up the model includes the steps required to apply the model for a given study. It is somewhat related to validation, both for informing what types of studies that VisionEval are appropriately sensitive to and interpreting the results. See the Getting Started page on the wiki for an overview of getting started initially.

<!--
## 9.1 Setup

VisionEval uses a graphical user interface (VEGUI) that is recommended for most users. Through the GUI the user can enter the data required to run model, to include viewing and adjusting default inputs and parameters. The user can also review and visualize the model outputs, to include the performance metrics described in the previous section. The rest of the steps required to run the model in the background are handled by VEGUI. Previous runs can be reviewed in the GUI, to include tutorial examples. References for learning more about VEGUI include:

+ A video tutorial (coming soon) will explain the layout of the VEGUI and walks the viewer through running and visualizing a simple scenario.
+ A brief tutorial](https://github.com/visioneval/VisionEval/wiki/VERPAT-Tutorial-Running-the-Model) on how to set up and run VERPAT through VEGUI is part of the [VisionEval wiki](https://github.com/visioneval/visioneval/wiki).

An important companion feature of VEGUI is the VEScenarioViewer. The latter allows the user to build, run, and compare multiple scenarios in a graphical environment. The many different available performance measures can be visualized, enabling users to zero in on those with the greatest differences or sensitivity to actions or assumptions coded within each scenario. Further information about the VEScenarioViewer include:

+ An introductory video tutorial (coming soon) will explain basic VEScenarioViewer functionality and use.
+ A separate video tutorial  will show how VEScenarioViewer can be used to compare two different scenarios.
+ The viewers are customized for the VisionEval models they work with but display nearly identical information. A [VERPAT example](https://htmlpreview.github.io/?https://github.com/VisionEval/VisionEval/blob/master/sources/VEScenarioViewer/verpat.html) and [VERSPM example](https://htmlpreview.github.io/?https://github.com/VisionEval/VisionEval/blob/master/sources/VEScenarioViewer/verspm.html) illustrate typical comparisons. 

Advanced users can run VisionEval by creating or modifying R scripts. The user is responsible for entering all inputs. Running VisionEval from scripts provides maximum flexibility in how scenarios are created and tested, capture intermediate outputs, and testing new or modified objects. For example, an advanced user might automatically build scenarios from a control file that varies certain inputs and writes the necessary input files rather than manually coding and running each of them.
-->

<!--
## 9.1 Validation

_I would remove the following text, as it duplicates material above:_

```{
(VETravelPerformance/LoadDefaultRoadDmtValues)

VETravelPerformance/ [_LoadDefaultRoadDvmtValues_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#91-loaddefaultroaddvmtvalues>) Information is provided on roadway VMT by state and urbanized areas including heavy truck VMT per capita by state, heavy truck VMT per capita by urbanized area, LDV VMT per capita by urbanized area, and VMT proportions by urbanized area, vehicle type (LDV, heavy truck, bus), and road class (freeway, arterial, other). The user can either provide their own data as user inputs or can specify a state and urbanized area and the model will use default data. 

VETravelPerformance/ [_Initialize_](<https://github.com/gregorbj/Archive-VisionEval/blob/develop/api/VE_Training_March_13-14_2019/VE_Training.md#92-initialize-module>). RUN AUTOMATICALLY BY VISIONEVAL WHEN THE MODEL IS INITIALIZED.  This module processes and checks user inputs used by several modules in the VETravelOPerformance package are valid (many with several valid options, proportions sum to 1), including those used .

Validation is the assessment of a model's suitability for its intended purpose, often informed by comparisons against information not used in its original development. In traditional transportation planning models the comparison of observed versus modeled link flows is often a key component of validation. VisionEval is a data-driven model in that most of its inputs values are exogenously defined rather than emergent behavior from complex mathematical equations. Its aggregate representation of travel demand dictates that it be validated at the same level, with an emphasis on a wider number of comparisons than many traditional models.

The metric used in validation can range from relatively few, such as per-capita mobility estimates (e.g., VMT and VHT by mode), to a large number of more detailed targets. Examples of the latter include comparisons to external sources (e.g., HPMS data, DMV data), sensitivity tests of key variables, and comparisont to comparable communities. An example of detailed validation criteria [used by the Oregon DOT]() provides examples of these targets. 

```{
see ODOT's VE-validation_AAMPO_20190614.docx
```
-->

There are several options for making adjustments in order to calibrate and validate the models. These adjustments vary in difficulty, and the most appropriate approach varies by module. From easiest to most difficult the options for making adjustments are:

+ _Self-calibration:_ Several of the modules are self-calibrating in that they automatically adjust calculations to match input values without intervention by the user.[Selected value should be validated to confirm the calculations are done correctly]
+ _Adjustment of model inputs:_ Some modules allow the user to optionally enter data that can be used to adjust the models to improve their match to observed conditions.
+ _Model estimation data_: Several modules use data specific to the region where the model is deployed, such as household synthesis. Functions within each module generate cross-tabulations required from these data.  Census PUMS data from Oregon were used to develop the original models, and should be replaced with [`Census PUMS`]() data for the modeled area.
+ _Model estimation scripts:_ An advanced user or developer can make adjustments to the model code itself in order to facilitate better matching observed local behavior or patterns. This, of course, is the most difficult option and opens up potential for significant errors, but it is possible for users that know what they are doing.

The main validation targets have historically included household income, vehicle ownership, vehicle miles of travel, and fuel consumption. The number of workers and drivers within each geography have recently become more widely used. These statistical comparisons can be made for the modeled area as a whole or for large geographies nested within them (e.g., Azones, Mareas). Sensitivity tests should be performed to evaluate the reasonableness (eg. correct direction and magnitude) of the VisionEval output estimates. Comparable community applications of VisionEval may also provide a reasonableness check that the model is functioning appropriately. 

Note: HPMS definition of VMT differs from that of VisionEval.  VisionEVal reports on all household travel regardless of where it occurs, and adds Commercial vehicle and Heavy Duty Truck and Bus travel on MPO roads.  HPMS reports vehicular travel of all modes on roads within the MPO boundary. 

Additional detail on model validation can be found [here](https://github.com/visioneval/VisionEval/wiki/VE-Validation--UNDER-CONSTRUCTION).

<!-- Moved to Validation Page 
## 9.3 More How
Adjustments can be made to specific modules within each package:

Essential...vs. fine tuning
[using local PUMS is necessary, PowertrainsAndFuels is good practice, most others are fine-tuning]
[can we put more meat in 7.1, classify by importance, show more detail on necessary, and have this be a drill-down detail on another page?]
[Can we group these by the concepts, or by the bulleted types in 7.1?  "package" organization are obtuse for basic user]
+ The `VESimHouseholds` package processes [`Census PUMS`]() data to derive parameters for several of its sub-modules. The default PUMS files in the `inst/extdata` folder from Oregon should be replaced with data for the area they are modeling. Some adjustments specific to simulated households by Azone include:
    + The average household size (`AveHhSize`) and proportion of one-person households (`Prop1PerHh`) can be set in the [azone_hhsize_targets.csv]() file.
    + The relative employment rate by age group by Azone can be specified to match observed differences across a metropolitan area or levels at various points of economic cycles. These changes are coded in the optional [azone_relative_employment.csv]() file. The relative employment rate is relative to the average employment rate for the worker group in the PUMS data (e.g., a value of 0.5 would be entered if the employment rate for 20-29 age group in one Azone was half the employment rate for persons in that age group in the metropolitan area).
    + The prediction of household income as a function of workers by age group and per captia income can be adjusted in the [azone_per_cap_inc.csv]() file. Note that adjustments to the relative employment rate described above will influence affect the distribution of incomes across households.

+ The `VELandUse` package also uses the [`Census PUMS`]() data, which can be further adjusted in two ways:
    + The mix of single family versus multi-family households will reflect local patterns if PUMS data for the modeled region are used instead of the default data from Oregon.
    + The proportion of households residing in mixed-use neighborhoods within each Bzone can optionally be set in the [bzone_urban-mixed-use_prop.csv]() file. Such adjustments are subjective, as the definition of "urban mixed-use" neighborhoods [derived from the Claritas data](https://nhts.ornl.gov/2009/pub/DerivedAddedVariables2009.pdf) in the [NHTS](https://nhts.ornl.gov/) are imprecise. 
    
+ Most of the parameters in the `VEHouseholdVehicles` package are self-calibrating. However, the relative driver licensing rate by age group can be coded in the [region_hh_driver_adjust_prop.csv]() file. 
+ There are few opportunities to adjust the parameters in the `VEHouseholdTravel` package, as most are derived from the [`NHTS2001`]() dataset and [`Census PUMS`]() input data. Note that the optionally specified driver licensing rates described above can substantially affect daily household VMT. It is possible to specify the percentage of household Short Trips SOV travel diverted to bicycles in the [azone_prop_sov_dvmt_diverted.csv]() file to better match observed local values. 
+ The default data inputs in the `VEPowertrainsAndFuels` package substantially affect modeled fuel consumption and vehicle emissions rates. These default inputs are contained in the `inst/extdata` folder of the source package. Note that the package needs to be built (installed) from the source package after adjustments have been made in order for the changes to have effect. 
+ The `VETravelPerformance` package is self-calibrating. However, the user must provide several estimates used as constraints during that process:
    + Estimates of urbanized area light-duty vehicle and heavy truck VMT (`UrbanLdvDvmt` and `UrbanHvyTrkDvmt`, respectively) must be coded in the [marea_base_year_dvmt.csv]() input file. 
    + The user must also provide a regional estimate of heavy truck VMT (`HvyTrkDvmt`) in the [region_base_year_dvmt.csv]() that is consistent with the urbanized area heavy truck VMT estimates.
    + The user should check the basis used for estimating commercial service VMT (`ComSvcDvmtGrowthBasis`) and heavy truck VMT (`HvyTrkDvmtGrowthBasis`).

## 9.4 Key Considerations
[Great to have this in 1 place! Group by Concept?]

The experience to date suggest that several model inputs and assumptions can be changed to better match observed local patterns and trends:

+ The choice of geographies used in VisionEval can influence validation results. For example, if economic conditions or driver licensing rates vary significantly across the modeled area it might be a good idea to define Azones to reflect those differences. 
+ PUMS data for the modeled region should be used in place of the Oregon data used in the original development of the model. This is done by simply replacing the [`Census PUMS`]() data in the `inst/extdata` folder with local data, which are then processed by several modules as part of a normal model run. [I think you have to rebuild the package, need to show how or have FHWA do this for you, keep options available for download]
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
-->