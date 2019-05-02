## Repositories

There are three repositories to serve different purposes:
 - [VisionEval](https://github.com/VisionEval/VisionEval): Public release version of VisionEval. There is one master branch only. This wiki is associated with the VisionEval repository. If you have a bug report or other issue, create an issue instead in the VisionEval-Dev repository.
 - [VisionEval-Dev](https://github.com/VisionEval/VisionEval-Dev): Main repository for developers and power-users who want to contribute code improvements. There are multiple branches, including `master` (which is can be considered the beta release) and `development` where active code development happens. Additional branches can be used to evaluate new features or pull requests. Developers / power-users should create issues and pull requests to this repository.
 - [VisionEval.org](https://github.com/VisionEval/VisionEval.org): Website repository. You can create issues here for website-related change requests.

See the [Repository Structure document in VisionEval-Dev](https://github.com/VisionEval/VisionEval-Dev/blob/readme-dev/Repository-Structure.md) for more details.

## Branches
  - The master branch of VisionEval contains the latest release version of the VisionEval resources.
  - Work is done in the development branch of VisionEval-Dev or an issue/feature branch off of development.

## Development Workflow
  - The master branch of VisionEval is only written to by a pull request from the master branch of VisionEval-Dev.
  - Work is done in the development branch or an issue/feature branch off of development
  - When an issue/feature is complete, it is merged into the development branch
  - Committing to any branch automatically runs the build and test system on Travis-CI
  - The framework, modules, models, and GUI are all always tested, as described [here](https://github.com/visioneval/VisionEval/wiki/Automated-Testing)
  - After all tests pass and when the contribution is deemed ready, a pull request is created to merge develop into master
  - The repository administrator handles the pull request and makes sure to also update related resources such as the wiki, documentation, issues, release notes, etc.

## Website Workflow
  - The [website](http://VisionEval.org) is in the https://github.com/VisionEval/VisionEval.org repository.
