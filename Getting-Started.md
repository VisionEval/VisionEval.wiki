## Overview 
The VisionEval software framework is written in the R programming language for statistical computing and graphics.  The purpose of the model system and framework is to enable models be created in a plug-and-play fashion from modules that are also distributed as R packages. A simple R script is used to implement a model by initializing the model environment and then calling modules successively.

The [repository](https://github.com/visioneval/VisionEval) is organized into two directories:
- The **sources** directory contains the following directories:
  - [visioneval framework](https://github.com/visioneval/VisionEval/tree/master/sources/framework/visioneval) package
  - [VE modules](https://github.com/visioneval/VisionEval/tree/master/sources/modules) such as VESimHouseholds and VESyntheticFirms
  - VE models such as [VERPAT](https://github.com/visioneval/VisionEval/tree/master/sources/models/VERPAT), [VERSPM](https://github.com/visioneval/VisionEval/tree/master/sources/models/VERSPM), and [VE-State](https://github.com/visioneval/VisionEval/tree/master/sources/models/VE-State).
  - [VEGUI](https://github.com/visioneval/VisionEval/tree/master/sources/VEGUI) graphical user interface for running and viewing tabular results
  - [VEScenarioViewer](https://github.com/visioneval/VisionEval/tree/master/sources/VEScenarioViewer) interactive multiple-run scenario viewer / visualizer for viewing results
- The **api** directory contains documentation of the model system. The [model system design](https://github.com/visioneval/VisionEval/blob/master/api/model_system_design.md) document is the most complete at the present time. VisionEval framework functions are documented in a [network visualization](https://gregorbj.github.io/VisionEval/website/visioneval_functions.html) of the functions and their call relationships.

## Installation and Setup

There are three paths to getting VisionEval running:

1. **Install from stand-alone Windows installer** Download a zipped folder with all dependencies include, for a specific version of R. This is the simplest way to quickly get VisionEval on your computer. This uses the installers on the [Releases](https://github.com/VisionEval/VisionEval/releases) page and further details are available on the [Downloads page of visioneval.org](https://visioneval.org/category/3download.html). This currently is designed for the Windows operating system.

2. **Install from source** This is a platform-independent path, which will install the current version of VisionEval directly from GitHub. This path ensures that the `visioneval` package will be integrated with all your normal R libraries, and may require substantial setup time to also install all dependencies. The steps for this path are described below.

3. **Clone or fork repository** If you are interested in contributing to the development of VisionEval modules, models, framework, or visualizer, choose this path. 

**Install from source**
  1. Install [R version 3.4.2 or later](https://cran.r-project.org) in a location where you have write access. 
  2. Start R and source the [install script](https://github.com/visioneval/VisionEval/blob/master/install.R). This script may take up to 20 minutes to run.  
  - Sourcing the script can be done via: `source("https://raw.githubusercontent.com/visioneval/VisionEval/master/install.R")`
  - If working within a proxy server (like ODOT), uncomment the four commented lines at the top of the script in order to get access to GitHub.  
  - If working with an R install without write access to its library folder (like ODOT), first change your library location to a write accessible location.  See `help('.libPaths')`.

## Running VE Models

There are multiple ways to run VisionEval models.  VisionEval models can be run via the command line or via the GUI, and can be run for one scenario or multiple scenarios in parallel.  Results can be viewed in tabular form or with the interactive VEScenarioViewer.  This repository contains three complete example models - VERPA, VERSPM, and VEState.

### Running VERPAT or VERSPM from the R command line

After installing from the stand-alone installer (path 1, above), you can run the VERPAT or VERSPM using the helper functions `verpat()` or `verspm()`.

If you installed from source, follow the below steps:

  1. Git clone this repository to your computer in order to get the example models.  A zipped version of the repository is available [here](https://github.com/visioneval/VisionEval/archive/master.zip) for download.

  2. Start R and run the following commands:

```
#VERPAT
full_path = "your/path/to/VisionEval/sources/models/VERPAT"
setwd(full_path)
source("run_model.R")

#VERSPM
full_path = "your/path/to/VisionEval/sources/models/VERSPM/Test1"
setwd(full_path)
source("run_model.R")
#VEState
full_path = "your/path/to/VisionEval/sources/models/VE-State"
setwd(full_path)
source("run_model.R")
```
  3. See the VERPAT [tutorial](https://github.com/visioneval/VisionEval/wiki/VERPAT-Tutorial-Running-the-Model) for more information.

### Running VEGUI to then run a model

After installing from the stand-alone installer (path 1, above), you can run the VEGUI using the helper functions `vegui()`.

If you installed from source, follow the below steps:
 
  1. Git clone this repository to your computer in order to get the example models.  A zipped version of the repository is available [here](https://github.com/visioneval/VisionEval/archive/master.zip) for download.
  2. Start R and run the following commands:

```
library("shiny")
full_path = "your/path/to/VisionEval/sources/VEGUI"
setwd(full_path)	
runApp('../VEGUI')
```
  3. VEGUI should launch in your browser
  4. Click "Select Scenario Script" and navigate to the VERPAT, VERSPM, or VEState run_model.R script in your local repository
  5. Click "Run" and then "Run Model" to run the model
  6. See the VERPAT [tutorial](https://github.com/visioneval/VisionEval/wiki/VERPAT-Tutorial-Running-the-Model) for more information.

**Note: VEGUI works best using parallel processing** but some Windows machines have problems due to lack of administrator access to open ports.  In that case, set `planType = "sequential"` in `your/path/to/VisionEval/sources/VEGUI/global.R`.  

### Running Multiple Scenarios of a Model

After installing from the stand-alone installer (path 1, above), you can run the multiple scenarios using the helper functions `verpat(scenarios = T)` and `verspm(scenarios = T)`.

If you installed from source, follow the below steps:

  1. Git clone this repository to your computer in order to get the example models.  A zipped version of the repository is available [here](https://github.com/gregorbj/VisionEval/archive/master.zip) for download.
  2. Start R and run the following commands, which run _hundreds of scenarios in parallel for a number of hours_:

```
#VERPAT
full_path = "your/path/to/VisionEval/sources/models/VERPAT_Scenarios"
setwd(full_path)
source("run_model.R")

#VERSPM
full_path = "your/path/to/VisionEval/sources/models/VERSPM_Scenarios"
setwd(full_path)
source("run_model.R")
```
**Note: To run these using multiple processors**, be sure to specify `planType = "multiprocess"` in the `run_model.R` script.  Some Windows machines have problems with the parallel processing due to lack of administrator access to open ports.  In that case, set `planType = "sequential"`.  

  3. Explore the relationship between input scenarios and results using VEScenarioViewer.  Try the interactive [VERPAT](http://gregorbj.github.io/VisionEval/sources/VEScenarioViewer/verpat.html) and [VERSPM](http://gregorbj.github.io/VisionEval/sources/VEScenarioViewer/verspm.html) examples scenario viewers (visualizers).
  4. See the VERPAT [tutorial](https://github.com/visioneval/VisionEval/wiki/VERPAT-Tutorial-Multiple-Scenarios) for more information.

## Develop Branch

The current release version of VisionEval is on the **master** branch.  The current development version is on
the **development** branch.  When working on develop (or a branch other than master), make sure to install the correct branch version of the packages and to use the branch example data.  To download, install, and test the develop branch resources, do the following:
  1. Git clone (i.e. copy) the develop branch to your computer. 
  ```
  git clone --branch develop --depth 1 git@github.com:visioneval/VisionEval.git 
  ```
  2. Run the same R commands above

A zipped version of the develop branch is available [here](https://github.com/visioneval/VisionEval/archive/development.zip).
