# Overview 
The VisionEval software framework is written in the R programming language for statistical computing and graphics.  The purpose of the model system and framework is to enable models be created in a plug-and-play fashion from modules that are also distributed as R packages. A simple R script is used to implement a model by initializing the model environment and then calling modules successively.

## Installation and Setup

There are two paths to getting VisionEval running:

1. **Install from stand-alone Windows installer** Download a zipped folder with all dependencies include, for a specific version of R. This is the simplest way to quickly get VisionEval on your computer. This uses the installers on the [Releases](https://github.com/VisionEval/VisionEval/releases) page and further details are available on the [Downloads page of visioneval.org](https://visioneval.org/category/download.html). This currently is designed for the Windows operating system. This path is described first.

2. **Clone or fork repository** If you area a Mac/Linux user, or if you are interested in contributing to the development of VisionEval modules, models, framework, or visualizer, choose this path. 

# Install for Windows

#### [Get VisionEval Here](https://github.com/VisionEval/VisionEval/releases/download/v1.0.0/VE-installer-Windows-R3.6.1.2019-07-15.zip)

*Note: 583 Mb download! Packaged for R 3.6.1*

[See this page for other R versions, 3.4.4 - 3.6.0](https://github.com/VisionEval/VisionEval/releases/tag/v1.0.0)

After installing R 3.6.1 and downloading the VE Installer from the link above, unzip the folder to the destination folder of your choice.

The link above will download a .zip file containing the following:
 - The VisionEval framework code
 - VE-RSPM, VE-RPAT, VE-GUI, VE-State and VE-ScenarioViewer 
 - All necessary R packages

To complete the installation and start VisionEval, simply:
   - Double-click **<tt>VisionEval.bat</tt>**

## Getting Started

Once you have been welcomed to VisionEval, you can follow the instructions under "Running VE Models" on the
<a href="https://github.com/VisionEval/VisionEval/wiki/Getting-Started">Getting Started</a> page.
Your destination folder contains everything you need from the VisionEval "sources" folder.

The installation also creates some convenience functions which will run the model test scenarios or start the VE GUI:
 - <tt>vegui()</tt> to start the GUI (navigate to your destination folder to find the scenario run scripts)
 - <tt>verpat()</tt> for the VERPAT test model
 - <tt>verpat(scenarios=TRUE)</tt> to run multiple scenarios in VERPAT
 - <tt>verpat(baseyear=TRUE)</tt> to run the alternate VERPAT sample scenario
 - <tt>verspm()</tt> for the VERSPM test model
 - <tt>verspm(scenarios=TRUE)</tt> to run multiple scenarios in VERSPM

## Requirements

If the above installation steps did not succeed, ensure that you have downloaded the appropriate version of VisionEval to match the version of R that you have installed.

#### R
The current version of VisionEval is built for the latest version of R, 3.6.1.  If you currently have another version of R installed, you can go to the [GitHub release page](https://github.com/VisionEval/VisionEval/releases) to download VisionEval for R. 

You can find the <a
href="https://cran.r-project.org/bin/windows/base/" target="_blank">R 3.6.1 installer for Windows here</a>.

#### RStudio (optional)
Many users find that <a href="https://www.rstudio.com/products/rstudio/#Desktop" target="_blank">RStudio</a> is a better version of the
standard R interface.  RStudio is particularly recommended if you plan to clone and explore the
<a target="_blank" href="https://github.com/VisionEval/VisionEval">Visioneval source code from GitHub</a>.


  3. See the VERPAT [tutorial](https://github.com/visioneval/VisionEval/wiki/VERPAT-Tutorial-Running-the-Model) for more information.

### Running VEGUI to then run a model

After installing from the stand-alone installer (path 1, above), you can run the VEGUI using the helper functions `vegui()`.


**Note: VEGUI works best using parallel processing** but some Windows machines have problems due to lack of administrator access to open ports.  In that case, set `planType = "sequential"` in `your/path/to/VisionEval/sources/VEGUI/global.R`.  

### Running Multiple Scenarios of a Model

After installing from the stand-alone installer (path 1, above), you can run the multiple scenarios using the helper functions `verpat(scenarios = T)` and `verspm(scenarios = T)`.

**Note: To run these using multiple processors**, be sure to specify `planType = "multiprocess"` in the `run_model.R` script.  Some Windows machines have problems with the parallel processing due to lack of administrator access to open ports.  In that case, set `planType = "sequential"`.  

  3. Explore the relationship between input scenarios and results using VEScenarioViewer.  Try the interactive [VERPAT](http://htmlpreview.github.io/?https://github.com/VisionEval/VisionEval/blob/master/sources/VEScenarioViewer/verpat.html) and [VERSPM](http://htmlpreview.github.io/?https://github.com/VisionEval/VisionEval/blob/master/sources/VEScenarioViewer/verspm.html) examples scenario viewers (visualizers).
  4. See the VERPAT [tutorial](https://github.com/visioneval/VisionEval/wiki/VERPAT-Tutorial-Multiple-Scenarios) for more information.

# Repository Organization

The [repository](https://github.com/visioneval/VisionEval) is organized into two directories:
- The **sources** directory contains the following directories:
  - [visioneval framework](https://github.com/visioneval/VisionEval/tree/master/sources/framework/visioneval) package
  - [VE modules](https://github.com/visioneval/VisionEval/tree/master/sources/modules) such as VESimHouseholds and VESyntheticFirms
  - VE models such as [VERPAT](https://github.com/visioneval/VisionEval/tree/master/sources/models/VERPAT), [VERSPM](https://github.com/visioneval/VisionEval/tree/master/sources/models/VERSPM), and [VE-State](https://github.com/visioneval/VisionEval/tree/master/sources/models/VE-State).
  - [VEGUI](https://github.com/visioneval/VisionEval/tree/master/sources/VEGUI) graphical user interface for running and viewing tabular results
  - [VEScenarioViewer](https://github.com/visioneval/VisionEval/tree/master/sources/VEScenarioViewer) interactive multiple-run scenario viewer / visualizer for viewing results
- The **api** directory contains documentation of the model system. The [model system design](https://github.com/visioneval/VisionEval/blob/master/api/model_system_design.md) document is the most complete at the present time. VisionEval framework functions are documented in a [network visualization](https://gregorbj.github.io/VisionEval/website/visioneval_functions.html) of the functions and their call relationships.


## Develop Branch

The current release version of VisionEval is on the **master** branch.  The current development version is on
the **development** branch.  When working on develop (or a branch other than master), make sure to install the correct branch version of the packages and to use the branch example data.  To download, install, and test the develop branch resources, do the following:
  1. Git clone (i.e. copy) the develop branch to your computer. 
  ```
  git clone --branch develop --depth 1 git@github.com:visioneval/VisionEval.git 
  ```
  2. Run the same R commands above

A zipped version of the develop branch is available [here](https://github.com/visioneval/VisionEval/archive/development.zip).
