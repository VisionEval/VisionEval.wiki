# Next release
  - Merged add_scenario to develop since now passing tests!
  - Includes all UI, Scenario Viewer, and VERSPM updates
  - RSG finished Scenario Viewer updates for VERSPM integration
  - @Matt now updating the tutorial, and plan to be done by end of week
  - Plan to pull through to master (to "release") once tutorial updated
  - @Matt to add .gitignore to the data folder and remove existing files since they will be recreated by the tests
  - Should update install script to just pull depth of 1 for a shallow pull of files to save download time
  - @Matt to make sure all tests passing (i.e. deal with Travis package caching as needed)

# Next steps
  - FHWA and ODOT review
  - Brian continue working on VEState (and VERSPM as a result when needed)
  - RSG and FHWA work on installer/build improvements (see below)
  - After review and revisions, FHWA pulls to VisionEval.org

# Project management
  - @Brian review [issues](https://github.com/gregorbj/VisionEval/issues) and close, comment 
  - Discuss build improvement ideas - data files, list of packages, install script, etc.
    - Using the new Travis for Windows may help avoid the 50 minute build time max and make building/installation improvements easiers, see [#226](https://github.com/gregorbj/VisionEval/issues/226)
  - Leave PR[#215](https://github.com/gregorbj/VisionEval/pull/215) open and fix as needed
  - Everyone work in a feature branch of develop and then create a pull request for your bundle of work for all to review (and for Travis to test) before it gets committed to develop
