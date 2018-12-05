## VEGUI
  - Work complete, currently working on reconciling revisions with VEState revisions below, see PR[#222](https://github.com/gregorbj/VisionEval/pull/222)
  - Will update tutorial, test, and pull through to master in the immediate future

## VEScenarioViewer
  - Pie charts replaced with bar charts, see [#203](https://github.com/gregorbj/VisionEval/issues/203)
  - Finalizing VERSPM integration
  - Will merge to develop after we get VEGUI integrated released

## VEState 
  - See Brian's [notes](https://github.com/gregorbj/VisionEval/wiki/VE-State-Status#ve-state-bzone-synthesis-documentation-and-testing)
    - A standardized approach to module documentation has been developed
    - Changing DevType to LocType throughout VE-RSPM code
    - Created a VESimLandUseData Package
    - Estimating the models for synthesizing Bzones
    - Created an Initialize module
    - CreateSimBzones module created
    - A new module test setup has been developed

## Installation / Deployment
  - See Jeremy's add-on [issue](https://github.com/gregorbj/VisionEval/issues/216) to construct a standalone VisionEval installer that can work on all platforms where you can install R 3.5.1. 
  - Let's discuss, and also discuss using [Docker with Travis](https://docs.travis-ci.com/user/docker/) and [GitHub releases](https://docs.travis-ci.com/user/deployment/releases) for deployment as well

