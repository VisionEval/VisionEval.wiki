
**Outline of Best Practices**
* [Household Synthesis](#1)
* [Best Practices for selected inputs](#1) 
* [Best Practices for VE-State inputs](#2) 
* [Common errors:](#3)

ODOT Application, clean us slides 35-45 from [Apr2019 VE Training](https://github.com/VisionEval/VisionEval/wiki/VERSPM-Training/VE-RSPM_Training_Draft_Slides_3-15-19.pdf)

# 1. Best Practices for selected inputs
The File_Summary.XLSX lists all the input files (VE-RSPM & VE-State0 with a short description and various attributes. The "Category" field is used to help structure the input process, as discussed below.

Place Types:  Something like slide 39 of [VE Training Slides](https://github.com/VisionEval/VisionEval/wiki/VERSPM-Training/VE-RSPM_Training_Draft_Slides_3-15-19.pdf). 

## Set-up Inputs: 
Shouldn’t change much from the download, unless you want your own deflators, etc.  Will need to identify the years you will be running, etc.
**ODOT’s VE-State Geographies (geo.csv):**
* AZones = Counties; Mareas = MPOs (can be multi-county)
* Location Type (Metro, Town, Rural) = MPOs are “Metro”, UGBs smaller than MPOs are “Town”, rest is “Rural”
* MArea Area Types (Center, Inner, Outer, Fringe) = based on VE-State EAP-SLD-based definition here.  ODOT builds TAZ-level place type maps for all MPOs to generate. See below. 

## Land Use Inputs:  
This would include all the inputs in the  attached File_Summary.XLSX with category="LandUse" or "Demog", roughly a dozen files. some sources identified in the attached file summary.  

* Demog:  Pop (GQ optional) & demographic input by azone (county);  
* Land Use: Employment, dwelling unit (& inc quartile), bzone lat-lon, emp, Built Form ‘D’s
* 3 shaded input files are optional/use defaults of all 1s or all NAs
### Defining "Location type" & "Area Type" 
ODOT develops place type maps from local MPO travel demand model TAZ data for MPO RTP;s base and future year (pop, emp by type, adding acres and 2010 EPA SLD data Built form “D” values). We have a place types R-script we could share if interested that uses TAZ data as input, we are currently adapting the script for the updated VE “D” variables from SLD.  
* How do you define “Location Type” (metro, town, rural)?
Generally we assume land in MPO boundaries to be Metro, urban areas smaller than MPOs land inside their UGB is a town. Everything else is rural.
Note that if you want to further refine within the MPO, place types can identify low density areas that you might consider “rural” and areas that less accessible/more isolated (don’t have access to broader transit service) as “town”)
There are official state population forecasts done for each urban area that helps with the population inputs.  We did a trick with LEHD where we used the boundaries identified above to designate location types, and then used LEHD to calculate worker flows between county home location-to-work LocType (any county).
* How to define “Area Type” (center, inner, outer, fringe)? What criteria do you use?
“Area Type” is based on a mix of activity density levels and destination accessibility levels, as disussed in VE-State EAP-SLD-based documentation here.  
ODOT uses place types by local travel model TAZ within MPOs (MAreas), and generate VE input for these 2 dimensions (see below calculations) from pop & emp data by TAZ. By using local travel model TAZ data which has base and fute pop & emp, we can create a future version of these 2 variables and thus the VE-State area type inputs we calculate cover different areas over time: 
* activity density  = TAZ-level (HHs+Emp+GQ/2.5)/unprotected acres(parks & water removed)  .  SLD D1B is roughly the same.
* destination accessibility = TAZ-level as shown below.  There’s not an equivalent SLD attribute, but some of the D5* attributes are similar.
* Destination accessibility (D5)Harmonic mean of Employment within 2 mi and Pop within 5mi  
(2 * TotEmp_InDist2mi * Pop_InDist5mi) / (TotEmp_InDist2mi + Pop_InDist5mi). 
Levels:  VL = 0 - 2e3, L = 2e3 - 1e4, M = 1e4 - 5e4, H = 5e4+.

For the design VE-State input, here is the equivalent SLD attribute
* Design... =  (d3bpo4)

## Transport Inputs:  

### V+F:  
* ODOT can share our inputs/PowerTrainsAndFuel packages for Oregon legislative policies, they are customized for Oregon (eg packages were built by Brian Gregor here).  Based on our discussion, these are not the same in WA (no Zero Emission Vehicle program with 10-CA-led states; no Low Carbon Fuel Standards policy).  You can borrow our “Reference” for now, but may want to develop WA-version, could benefit from discussion with your DEQ/DOE peers.
* In general, ODOT has a 5% biodiesel and 11% ethanol (gas additive) requirement statewide that is used by all vehicles including transit.  You should find out WA equivalent.
### Pricing: 
Most of these will be state-led actions, reflecting your own local/state policies. 

### Actions (Local Actions):  
Area type definitions of MArea inputs in VE-State (TDM, parking, CarService)  
* Most of these are local actions within MAreas (including transit agencies), reflective of their local plans, and/or sources noted in the file_summary (HPMS road lane-miles, NTD transit service miles). Others are called out below.
* Actions-CarSvc (shaded):  Definition of CarService, could borrow from ODOT.  WE can provide more background if desired, on the source.
* Actions-ITS (shaded):  WA has more advanced ITS operations than OR, so may not want to use ODOT values for “speed smoothing”, “other ops”.  
* Building place type land use data from local MPO TAZ data, as noted above, you will be able to develop the more aggregate “area type” place-type inputs needed by VE-State.

* How to develop freeway/arterial lane miles by metro area? 
ODOT uses both state and local roadways as reported by Functional class to HPMS. 
We get this information by MPO from ODOT’s HPMS submittal team. We use the lane-length values as lane mile inputs, aggregating as follows:
* Fwys = "Interstate "& "Other Freeways & Expressways"
* Arterials = "Other Principal Arterial" & "Minor Arterial" 
We ignore Major/Minor collectors and Local streets.

## Customized VE packages: 
These require rebuilding VE packages with local /extdata/ files)
-	VESimHouseholds – Update to use WA PUMS. FHWA/Volpe can help with this, contact Jeremy Raw/Dan Flynn.
-	PowertrainsAndFuels – You are welcome to use (with caution), Oregon’s VE-State inputs that are under-development (see link above).


# 3. Common errors:
MANY FILES HAD DATA FOR YEARS OTHER THAN MODEL RUN YEARS
- This is an error. Files can only have data for model run years.

Check all of the VESimLandUse package module azone input files, have same azone order (future bug fix to resolve)

region_base_year_dvmt.csv
- Replace StateAbbrLookup with NA (was Oregon)
  This was a warning not an error. Using NA calculates regional truck travel based on urbanized area average per capita. Using OR would calculate using the statewide per capita average.

Input files in different modules need to be consistent. 
- zero land area for an Azone-location type when there are non-zero values for households in that Azone-location type
- zero land area for an Azone-location type when there are non-zero values for employmentin that Azone-location type

Input file rules:  Something like slide 17 of [VE Training Slides](https://github.com/VisionEval/VisionEval/wiki/VERSPM-Training/VE-RSPM_Training_Draft_Slides_3-15-19.pdf). 
overall pieces to running:  Something like slide 15 & 7 of [VE Training Slides](https://github.com/VisionEval/VisionEval/wiki/VERSPM-Training/VE-RSPM_Training_Draft_Slides_3-15-19.pdf). 

