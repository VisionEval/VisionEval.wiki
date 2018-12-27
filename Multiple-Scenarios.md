Support for setting up and running multiple scenarios is inspired by the [RPAT Viewer Pilot](https://github.com/gregorbj/RPAT_Viewer_Pilot/blob/master/automating_rpat.md).  Much of the development related to this work is done under [this](https://github.com/gregorbj/VisionEval/milestone/17) milestone.

## Design
  - Add new [VEScenarios](https://github.com/gregorbj/VisionEval/tree/master/sources/modules/VEScenario) package that does the following:
    - multi-run / scenario builder
    - runs scenarios outside the GUI in parallel 
    - gathers results from the multiple scenarios
    - generates the [Visualizer](https://github.com/gregorbj/VisionEval/tree/master/sources/VEScenarioViewer) output file

## Examples 
  - The example implementation for VERPAT is [here](https://github.com/gregorbj/VisionEval/tree/master/sources/models/VERPAT_Scenarios)
  - The example implementation for VERSPM is [here](https://github.com/gregorbj/VisionEval/tree/master/sources/models/VERSPM_Scenarios)
