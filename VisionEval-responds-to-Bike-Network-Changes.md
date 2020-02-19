## Project Overview
A 2020 OregonDOT-Metro-NITC research project being led by Joe Broach of Portland State University, will update VisionEval code (VE-RSPM) to enable VisionEval to respond to bike networks as perceived by differnt users. This includes the following elements.  

/* - Incorporation of **land use built form "Ds"** as variables in core VE methods. Previously such attribtues were limited largely to either a simplified mixed use measure and post-processing travel elasticities applied in VE-RPAT.  The following built form attributes are included as zonal attributes and link to a household's home and work locations, as estimated with 2010 EPA Smart Location Database census block group data:
  - Activity Density - Density of households and jobs per land area
  - Diversity - Mix of households and jobs
  - Destination Accessibility - Various measures of the accessibility of households and jobs for the bzone. 
  - Transit D - Transit frequency Level of service within an accessible distance of the bzone.    
- Updated estimation of the core VisionEval TravelDemand package using **2009 NHTS** (previously 2001 NHTS)
- Updated **output travel metrics of all household modes** (Vehicle, transit, bike, walk), incorporating the built form variables noted above. Both VMT and trips are estimated for each household in each modeled year. 
/*

The following figures highlight the selected changes that the model makes to the VE-RSPM packages and modules.


### User Impact
The VisionEval Bike upgrades will change both methods, inputs and outputs.  Methods will reflect the new functional form of travel by mode, and new data (updated NHTS2009 and EPA SLD land use data), leading to different outcomes for household travel by bike.  

Users will need to input more assumptionson the bike network at the most detailed Bzone level. 

### Status
The multi-agency research agreement was signed in early 2020.  The Research team anticipates the project will last roughly 12-18 months.  As with other VE research, additional efforts may be needed to implement the work within the VE codebase. 

### For More information
The original research project is documented by ODOT ([here](https://www.oregon.gov/odot/Programs/ResearchDocuments/SPR788RSPMTool.pdf)) and NITC ([here](https://trec.pdx.edu/research/project/881/Incorporate_Emerging_Travel_Modes_in_the_Regional_Strategic_Planning_Model_(RSPM)_Tool)). An article in the Nov 2018 Journal of Transportation and Land Use ([JTLU Vol.11, No.1](https://www.jtlu.org/index.php/jtlu/article/view/1191)) documents the vehicle travel portion of the research.  

This project also served as the pilot for a VisionEval Contributor Review Team process in 2017.  Additional Documentation on the model shared in that review can be found [here](https://github.com/VisionEval/VisionEval/wiki/Meeting-%233-Example-Contribution).

The following people were involved either in the original research project, the VE Contributor Review Team pilot, or in the current implementation in VE code repositories. 

  - Joe Broach, Portland State University
  - Josh Roll, ODOT Research
  - Kristi Currans, Arizona State Universion
TAC:
  - Brian Gregor, OSA
  - Tara Weidner, ODOT
  - Liming Wang, PSU PI, Lead Academic Researcher
  - Jeremy Raw, FHWA

****FIx LIST**

Contact:  Joe Broach, PSU 
If you are interested in implementing the model in your region, please contact Tara Weidner/ODOT. 