This page summarizes the inputs by concept [this should include links to example input .csv files, such as this for [azone_hh_pop_by_age.csv](https://github.com/VisionEval/VisionEval/blob/master/sources/models/VERSPM/Test1/inputs/azone_hh_pop_by_age.csv)] 

A set of sample inputs for VERSPM can be found [here](https://github.com/VisionEval/VisionEval/tree/master/sources/models/VERSPM/Test1/inputs/).  Definitions can be found [here](https://github.com/VisionEval/VisionEval/wiki/VE-Definitions---UNDER-CONSTRUCTION).

**Definitions used by VisionEval, organized by the following VERPSM Concepts**
 * [Household Synthesis](#1)
 * [Vehicles & Fuels](#2)
 * [Congestion, freight, and emissions](#3)
 * [Household Travel, Costs, & Budgets](#4)
 * [Local policy actions](#5)
 * [Setup & Validation](#6)

# 1. Inputs -- Household Synthesis
[repeat intro from Concepts page]VisionEval takes statewide population inputs, assembles them into households with demographic attributes, and allocates them to input BZone-level dwelling units. Separately BZones are attributed with employment and land use attributes (location type, built form ‘D’ values, mixed use, .  Household members are identified as workers and drivers and number of household vehicles are estimated. Each home and work location is tied to a specific BZone and its associated attributes.

## Household Attributes
  * PUMS data (rebuild in VESimHousehold package); Oregon default data
  * Azone level forecast number of persons by 6 age groups 
    * for regular households [[azone_hh_pop_by_age.csv](https://github.com/VisionEval/VisionEval-Dev/blob/readme-dev/docs/tutorials/verspm/Modules_and_Outputs.md/#createhouseholds)]
    * for group quarters households (can be 0)[[azone_gq_pop_by_age.csv](https://github.com/VisionEval/VisionEval-Dev/blob/readme-dev/docs/tutorials/verspm/Modules_and_Outputs.md/#createhouseholds)]
  * Azone-level forecast of average per capita income for regular & non-institutional group quarters households [filename]
  * Optional constraints on regular households (else assume PUMS value?) [filename]
    * Azone level forecast of average household size for regular households 
    * Azone level forecast of proportion of regular households that are single-person households 
## Land Use Attributes
  * bzone_unprotected_area.csv file lists the Urban area, Town area, and Rural area in each Bzone that is developable by model run year. Land that is developable excludes large water bodies and areas that are protected from being developed (e.g. park land).
  * bzone_network_design.csv file tabulates pedestrian-oriented intersections per square mile by Bzone and model run year. Pedestrian-oriented intersections are intersections having four or more legs of low-speed roads (<= 30 MPH) which permit pedestrian travel and other pedestrian paths.
  * BZone level employment  identifies the number of total jobs, retail jobs, and service jobs by Bzone and model run year.[bzone_employment.csv]
  * (Optional) constraints on employment. employment rate by age and Azone relative to the employment rate for the model  [azone_relative_employment.csv]
  * numbers of single-family dwelling units, multifamily dwelling units, and group quarters units by Bzone and model run year.[ bzone_dwelling_units.csv]
  * Costliness of housing.  distribution of households by Azone income quartile by Bzone and model run year.[bzone_hh_inc_qrtl_prop.csv]
  * bzone_lat_lon.csv file lists the latitudes and longitudes of the centroids of each Bzone.

## Land Use-Household linkages
  * bzone_urban-town_du_proportions.csv file lists the proportions for single-family, multifamily, and group quarters dwelling units in each Bzone in each model run year that are in Urban locations, and the proportions that are in Townlocations.
  * bzone_urban-mixed-use_prop.csv file allows users to establish targets for the proportion of households in each Bzone that are located in urban mixed use neighborhoods. If the value NA is entered, the model will calculate the proportion .

## Policy Levers
* bzone_parking.csv file identifies for each Bzone and model run year
  * Average number of free parking spaces per single-family dwelling
  * Average number of free parking spaces per multifamily dwelling unit
  * Average number of free parking spaces per group quarters resident
  * Proportion of workers working in the Bzone who pay for parking
  * Proportion of workers paying for parking who are part of a cash-out program
  * Average daily cost for long-term parking
* bzone_carsvc_availability.csv file identifies the level of car service (high or low) by Bzone and model run year.
* bzone_travel_demand_mgt.csv file identifies by Bzone and model run year the proportion of workers working in the Bzone who participate in a strong employee commute options program and the proportion of households residing the the Bzone who participate 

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

# 4. Household Travel 7 Budgets Inputs 
  * bzone_transit_service.csv: Input within metropolitan areas, that defines the neighborhood (Bzone) transit accessibility and service frequency, or [Transit D](). CAUTION: Needs to be consistent with overall marea_transit_service.csv. 
  * marea_transit_service.csv file identifies the annual revenue service miles for each of the 8 transit modes listed above by Marea and model run year.
  * marea_lane_miles.csv file identifies the lane-miles of freeways and lane-miles of arterials in the urbanized area portion of each Marea by model run year.

# 5. Inputs -- Pricing [Add table like in ODOT UG, maybe better in best practices?]
Pricing is one of the most effective and market-based policy in reducing vehicle miles travelled, promoting healthy active modes, and reducing energy use and emissions.  In VE the following pricing types combine to make up the travel costs faced by households relative to household budget:
  * **Energy Costs to run vehicles and associated variable use taxes**; This includes fuel and/or electricity costs, gas taxes, mileage (i.e. VMT) taxes, congestion taxes (typically only implemented in the statewide version), carbon taxes, pay-as-you-drive (PAYD) insurance, and parking pricing.
Per Mile Fees (Gas, VMT, Carbon in 2005$)(DEFAULT)
Several per mile fees combine to make up the roadway travel costs faced by households in RSPM.  As discussed above they are typically default values used consistently across the state for each modeled year.  They reside in the costs.csv file, as shown in Table 4 and 5.
    * Fuel & Electricity Costs – Cost for fuel and or electricity to run vehicles.  This is defined as the average cost of gasoline fuels excluding taxes in dollars per gasoline equivalent gallon. 
    * Gas Tax – Taxes on gasoline (in dollars per gallon)
    * VMT Fee– Road user fee collected from all vehicles per mile travelled (in dollars per vehicle mile)

  * **Congestion Charges** – The fee collected to manage congestion, by charging a higher price during congested periods, and thereby reducing demand and freeing capacity for higher value users such a freight movement. Separate price schemes can be set by year to be imposed only during severe or extreme congestion (in 2005 dollars per vehicle mile, where imposed (congestion_charges.csv)
  
  * **Other costs of vehicle ownership and use that the household pays directly**; This includes vehicle depreciation, vehicle maintenance, tires, finance charges, insurance, and registration. These costs primarily affect vehicle ownership, including CarService substitution with indirect impacts on VMT.  
  * **External costs** that are paid for by society as a result of the household's vehicle travel; This includes social and environmental costs that accrue to society but are not typically paid for by vehicle users. These costs include air pollution, climate change, energy security, safety, noise, and other resource impacts(e.g., water pollution). Social costs are calculated on a per VMT, per gallon, or per metric ton of CO2 basis so that they can be added to other taxes for scenarios in which it is assumed that some or all of these external costs will be paid by drivers.
  * **Road system costs**; This includes costs for roadway expansion, other modernization projects, preservation, operations, maintenance and administration. These costs were developed for the STS to compare with total vehicle use taxes (e.g. gas, mileage, congestion) to determine whether sufficient revenues were generated to cover costs.
  * **Parking pricing** is a trip-based cost, commonly paid for at one or both ends of a trip, and sometimes paid for on a monthly basis. The standard practice for handling parking pricing in urban travel demand models is to include it in the trip costs for auto travel. GreenSTEP handles parking pricing in a more general way within a household budget framework, where overall travel costs impact a household’s daily VMT. Two types of parking costs are addressed in the model - parking costs at places of employment and parking costs at other places. Daily parking costs are calculated for each household and added in with other variable costs.  This includes fees for parking at workplace (including cash-out policies) and for non-work trips.
  * **Pay-as-you-drive (PAYD) insurance** is automobile insurance that is paid strictly on a mileage traveled basis, rather than on a lump-sum periodic basis. On average, PAYD insurance does not change the amount that households pay for insurance. However, since the cost of PAYD to the motorist varies with the number of miles driven, there is an incentive to reduce travel to save money. It has been estimated that a PAYD insurance rate of 4 to 6 cents per mile, could reduce VMT from light vehicles by about 3.8%.  In RSPM the estimated effect of PAYD insurance will depend on what other travel costs are being paid as well, influencing the VMT estimated based on travel costs relative to the household budget. RSPM requires input on the proportion of households in the full Metropolitan area buying car insurance using PAYD (payd.csv).  A cost of 5 cents per mile (2005$) of PAYD insurance is used, a default value estimated through literature review and testing (payd.csv),

# 5. Inputs -- Local policy actions
ITS/Operations programs

ITS impact is modeled within RSPM, through speed reductions from basic and enhanced traffic operations, and active management of speed smoothing operational programs. Average speed on roadways in RSPM, is calculated as a function of congestion level and the type and amount of deployment of traffic operations programs. An average speed is associated with each roadway functional class (freeway or arterial) and congestion level. Those speeds are modified depending on the cumulative effect of user-specified deployment of the following traffic operations programs:
  *  Freeway ramp metering - Metering freeways can reduce delay by keeping mainline vehicle density below unstable levels. It creates delay for vehicles entering the freeway, but this is typically more than offset by the higher speeds and postponed congestion on the freeway facility. The Urban Mobility Report cites a delay reduction of 0 to 12%, with an average of 3%, for 25 U.S. urban areas with ramp metering.  Only urban areas with Heavy, Severe, and Extreme freeway congestion can benefit from ramp metering in RSPM
  *  Freeway incident management - Incident Response programs are designed to quickly detect and remove incidents which impede traffic flow. The UMR study  reports incident-related freeway delay reductions of 0 to 40%, with an average of 8%, for the 79 U.S. urban areas with incident response programs. This reflects the combined effects of both service patrols to address the incidents and surveillance cameras to detect the incidents. Effects were seen in all sizes of urban area, though the impacts were greater in larger cities. 
  *  Arterial access management– Access management on arterials can increase speeds by reducing the number of enter/exit points on the arterial and reduce crashes by reducing conflict points. Although improvements such as raised medians can reduce throughput by causing turning queue spillback during heavy congestion, other types of access management, such as reduced business ingress/egress points, show consistent benefits system-wide.
  *  Arterial signal coordination – Traffic signal coordination, particularly for adaptive traffic signals, can reduce arterial delay by increasing throughput in peak flow directions. UMR and other analysis estimates delay reductions of up to 6-9% due to signal coordination, with more potential savings from more sophisticated control systems. An average arterial delay savings was found to be about 1%.
  *  Enhanced ITS/Speed Smoothing programs– Insufficient aggregate performance data is available for a number of other current and future ITS/operations strategies.  These include: speed limit reductions, speed enforcement, and variable speed  limits that reduce the amount of high-speed freeway travel; advanced signal optimization techniques that reduce stops and starts on arterials;  and truck/bus-only lanes that can move high-emitting vehicles through congested areas at improved efficiency.
  *  Other Ops programs – Ability within VE allows flexibility within the model to accommodate future enhancements (other_ops.csv, other_ops_effectiveness.csv).  Further research and significant program investment would be needed to justify benefits in these enhanced ITS programs.

Inputs specifying the level of deployment of several roadway Intelligent Transportation System (ITS) programs, determine the area roadway speeds which influence fuel efficiency.   


Eco-Driving Practices (autos and trucks)

Eco-driving involves educating motorists on how to drive in order to reduce fuel consumption and cut emissions. Examples of eco-driving practices include avoiding rapid starts and stops, matching driving speeds to synchronized traffic signals, and avoiding idling. Practicing eco-driving also involves keeping vehicles maintained in a way that reduces fuel consumption such as keeping tires properly inflated and reducing aerodynamic drag. In RSPM, fuel economy benefits of improved vehicle maintenance are included in the eco-driving benefit. A default 19% improvement in vehicle fuel economy is assumed 
Vehicle operations and maintenance programs (e.g. eco-driving) based on policy assumptions about the degree of deployment of those programs and the household characteristics.  Vehicle operating programs (eco-driving) reduces emissions per VMT

The fuel economy of all household vehicles of participating households is increased by a factor representing the average fuel economy gains of persons who are trained in eco-driving techniques. 
An RSPM input (speed_smooth_ecodrive.csv) specifies the proportion of light duty vehicle drivers who exhibit eco-driving habits.  The same file makes similar assumptions on the proportion of other (commercial,heavy truck) drivers who are eco-drivers.  

Transportation Options Programs

In RSPM, each household is assigned as a participant or not in a number of travel demand management programs (e.g. employee commute options program, individualized marketing) based on policy assumptions about the degree of deployment of those programs and the household characteristics.   Individual households are also identified as candidate participants for car sharing programs based on their household characteristics and input assumptions on the market penetration of car sharing vehicles.  

Workplace TDM Programs

Level of deployment assumptions for TDM (at work and home locations) lead to reduced VMT, diverting travel to other modes.  Car Sharing reduces VMT through changes in auto ownership and per mile costs. 
Employee commute options (ECO) programs are work-based travel demand management programs. They may include transportation coordinators, employer-subsidized transit passes, bicycle parking, showers for bicycle commuters, education and promotion, carpool and vanpool programs, etc. The default assumption is that that ECO programs reduce the average commute DVMT of participating households by 5.4%.  It is assumed that all work travel of the household will be reduced by this percentage if any working age persons are identified as ECO participants
The proportion of employees participating in ECO programs is a policy input at the district level (prop_wrk_eco.csv).  The input assumes workers participate in a strong employee commute options programs (e.g., free transit pass, emergency ride home, bike rider facilities, etc.).  

Individualized Marketing Program 

Individualized marketing (IM) programs are travel demand management programs focused on individual households in select neighborhoods. IM programs involve individualized outreach to households that identify residents’ travel needs and ways to meet those needs with less vehicle travel. Customized to the neighborhood, IM programs work best in locations where a number of travel options are available. RSM assumes that households participating in an IM program reduce their DVMT by 9% based on studies done in the Portland area. IM programs target work as well as non-work travel and produce larger reductions than ECO work-based programs. Only the IM reduction is used for households that are identified as participating in both ECO and IM programs.

RSPM district-level inputs for IM programs (imp_prop_goal.csv) include an overall assumption for the percentage of households participating in an IM program.  A minimum population density of 4,000 persons per square mile necessary to implement a successful IM program and the requirement that the household reside an urban mixed-use district. The number of households identified as participating is the minimum of the number needed to meet the program goal or the number of qualifying households.

Vehicle/Fuels Technology Inputs 

Vehicle and Fuel Technology are expected to change significantly during the next 20-50 years as vehicles turn-over and the newer fleets are purchased.  The characteristics of the fleet of new cars and trucks are influenced by federal CAFÉ standards as well as state energy policies and promotions.  Local areas can contribute through decisions about the light-duty fleet used by local transit agencies and by assisting in deployment of electric vehicle charging stations and their costs in work and home locations, but otherwise have less influence on the characteristics of the future vehicle fleet, including auto, light truck, and heavy truck vehicles.   As a consequence, the RSPM inputs on vehicle and fuel technology are largely specified at the state level.  These include inputs that reflect the default assumptions included in the Metropolitan GHG target rules and a more aggressive future as specified in the Oregon Statewide Transportation Strategy.  These will both be available to provide sensitivity test to assess their impact on energy use and GHG emissions in the metropolitan area.

The key local contribution to these inputs is the bus electric/fuels inputs; although defaults can be used if no additional local data is available. These variables are briefly summarized below.

Vehicle age, fuel economy, and congestion 

Several input files specify vehicle attributes and fuel economy for autos, light trucks, heavy truck, and transit vehicles.  Four vehicle powertrain types are modeled : 
•	ICE - Internal Combustion Engines  having no electrical assist; 
•	HEV - Hybrid-Electric Vehicles  where all motive power is generated on-board; 
•	PHEV - Plug-in Hybrid Electric Vehicles where some motive power comes from charging an on-board battery from external power supplies; 
•	EV - Electric Vehicles where all motive power comes from charging an on-board battery from external power supplies. 

Household owned vehicles -- sales mix; %LtTrks & veh age from household and the regional trends for its area.  These combine with sales mix (powertain mix). Each Powertrain in each year has an associated fuel efficiency and power efficiency assumptions for PHEVs (MPG for PHEVs in charge-sustaining mode). For EVs and PHEVs, battery range is specified.  
All other vehicles -- skip sales and jump directly to the mix of vehicles on the road in the modeled year, adjusted by inputs. 

User inputs on vehicle age adjustment factors by vehicle type and year. The purpose of this input is to allow scenarios to be developed which test faster or slower turn-over of the vehicle fleet
Households and commercial fleets operate a mix of passenger autos and light trucks or SUVs.  This mix has an impact on fuel economy.  In RSPM a file contains base year and target values for the proportion of the passenger vehicle fleet that is light trucks for each Metropolitan division (lttruck_prop.csv), 

NOTE: the actual EV-HEV split depends on whether enough households have their 95Th percentile daily travel within the EV battery range 

Vehicle Fuel Technology

A second set of inputs specifies the attributes of the fuels and their contributions to GHG emissions (fuel_co2.csv).  This file contains information on lifecycle CO2 equivalent emissions by fuel type in grams per mega joule of fuel energy content. Fuel types are ultra-low sulfur diesel (ULSD), Biodiesel, reformulated gasoline (RFG), CARBOB (California Reformulated Gasoline Blendstock for Oxygenate Blending), Ethanol, compressed natural gas (CNG), LtVehComposite. The latter category is a blend of the carbon values of all of the fuel types relative to the proportions in which they were used in 1990. This allows the model to be more easily run to simulate lower carbon content of fuels without having to specify the relative proportions of each specific fuel type.   The additives in fuel sold that contribute to GHG emissions.  These include the average ethanol proportion in gasoline and biodiesel proportion in diesel (auto_lighttruck_fuel.csv, comm_service_fuel.csv, heavy_truck_fuel.csv). 

Fuel Mix Shares (the remaining share is assumed to be diesel fuel):
  * PropGas – The proportion of bus miles using gasoline
  * PropCng – The proportion of bus miles using compressed natural gas

Biofuel Additives:
  * DieselPropBio – The biodiesel proportion of diesel fuel used
  * GasPropEth – The ethanol proportion of gasoline used

Electric Emissions Rate (Co2e lbs/ kwhr) of electricity consumed

Since electricity generation varies across the state, a local input to the model is the average cost and GHG emission rates of the local area.  The average cost of electricity per kilowatt hour (kWh) in dollars across the metropolitan study area is included in the file costs.csv, while the emissions rate (in average pounds of CO2 equivalents generated per kilowatt hour of electricity consumed by the end user) by district and forecast year is found in a separate input file (power_co2.csv).  Statewide default values for these inputs are available, if no local source is obtained.


## 4 Household Travel, Costs, & Budgets
* azone_vehicle_access_times.csv file contains user inputs regarding the average access times for owned vehicles and car service vehicles by Azone and model run year. Access time includes the time to get from the origin to the vehicle (or in the case of taxi or TNC, the time for the vehicle to get to the traveler) and the time to get from the vehicle to the destination (including time to park the vehicle). The input fields are:
  * OwnedVehAccessTime: Average amount of time in minutes required for access to and egress from a household-owned vehicle for a trip.
  * HighCarSvcAccessTime: Average amount of time in minutes required for access to and egress from a high service level car service for a trip.
  * LowCarSvcAccessTime: Average amount of time in minutes required for access to and egress from a low service level car service for a trip.

* azone_fuel_power_cost.csv file contains user inputs regarding the unit cost of vehicle fuel and electrical power. The input fields are:
  * FuelCost: Retail cost of fuel per gas gallon equivalent in dollars.
  * PowerCost: Retail cost of electric power per kilowatt-hour in dollars.

* azone_veh_use_taxes.csv file contains user inputs regarding vehicle use taxes including fuel tax and VMT (mileage) tax. It also includes input for levying a fuel-equivalent tax on travel by plug-in vehicles. The input fields are:
  * FuelTax: Tax per gas gallon equivalent of fuel in dollars.
  * VmtTax: Tax per mile of vehicle travel in dollars.
  * PevSurchgTaxProp: Proportion of equivalent gas tax per mile paid by hydrocarbon fuel consuming vehicles to be charged to plug-in electric vehicles per mile of travel powered by electricity.

* region_prop_externalities_paid.csv file contains user inputs regarding the proportion of vehicle externality costs (climate change costs, other costs) that are paid by vehicle users. The input fields are:
  * PropClimateCostPaid: Proportion of climate change costs paid by users (i.e. ratio of carbon taxes to climate change costs).
  * PropOtherExtCostPaid: Proportion of other social costs paid by users.

* Optional region_co2e_costs.csv file allows users to specify a different cost of carbon pollution than the cost included as a model parameter. Note that this is the cost imposed on society and future generations, not the cost to the vehicle user. To calculate the user cost, this cost is multiplied by the PropClimateCostPaid.
  * CO2eCost: Environmental and social cost of CO2e emissions per metric ton.

* region_road_cost.csv file includes unit costs for freeway and arterial operation, preservation, modernization, and other costs. Following are the input fields:
  * RoadBaseModCost: Average base modernization cost per light-duty vehicle mile traveled (dollars per vehicle mile). Base modernization includes roadway improvements exclusive of addition of lanes.
  * RoadPresOpMaintCost: Average road preservation, operations, and maintenance cost per light-duty vehicle mile traveled (dollars per vehicle mile).
  * RoadOtherCost: Average other road cost (e.g. administration, planning, project development, safety) per light-duty vehicle mile traveled (dollars per vehicle mile).
  * FwyLnMiCost: Average cost to build one freeway lane-mile (dollars per lane-mile).
  * ArtLnMiCost: Average cost to build one arterial lane-mile (dollars per lane-mile).
  * HvyTrkPCE: Passenger car equivalent (PCE) for heavy trucks. PCE indicates the number of light-duty vehicles a heavy truck is equivalent to in calculating road capacity.