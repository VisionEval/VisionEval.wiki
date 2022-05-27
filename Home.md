# VisionEval

## :rotating_light: ATTENTION VISONEVAL USERS :rotating_light:

User documentation for the VisionEval has moved to the new **User Guide** at [https://visioneval.org/docs/](https://visioneval.org/docs/). Content on the Wiki is being phased out to only contain pages documenting progress on the VisionEval project.

### Getting Started
VisionEval is a programming framework for disaggregate strategic planning models.  Background information is available on the project [Website](http://visioneval.org), including the [System Design](https://github.com/visioneval/VisionEval/blob/master/api/model_system_design.md).  This site is focused on management of the collaborative effort.  

Start with the [[Getting Started|Getting-Started]] page, the description of the [[VE Models|VisionEval-Models]], and the [[VERPAT Tutorial|VERPAT-Tutorial-Overview]], [[VERSPM Tutorial|https://github.com/VisionEval/VisionEval-Dev/blob/readme-dev/docs/tutorials/verspm/Main.md]], and the [[VERSPM Training|VE-RSPM-Tutorial]].  Model developers should also review the [[Developer Orientation|Developer-Orientation]] page.

[**Releases** of VisionEval are available here](https://github.com/VisionEval/VisionEval/releases).

An video introduction to VisionEval and the system design is available (37 minutes). This was recorded at a VisionEval training in September 2019:

<a href="http://www.youtube.com/watch?feature=player_embedded&v=-ylFbyLfhbw
" target="_blank"><img src="http://img.youtube.com/vi/-ylFbyLfhbw/0.jpg" 
alt="VisionEval Training Overview" width="240" height="180" border="5" /></a>


### Contributions

When considering contributing to VisionEval, start by reviewing the [Goals and Objectives](Goals-and-Objectives-of-VisionEval-Model-System) page and the [Contribution Review Criteria](https://github.com/visioneval/VisionEval/wiki/Contribution-Review-Criteria).  In addition, the [Working Together](Working-Together) page describes how we use version control and our test system, and the [Automated Testing](Automated-Testing) describes our test setup in more detail. Our [Development Roadmap](Development-Roadmap) should also be reviewed. 

Contributions are currently being reviewed by the [[Pilot Review Team|Review-Team-Charter]].

### Modules & Packages 
Modules perform individual tasks and are the fundamental building blocks of VisionEval code (e.g., create households). They perform single or multiple (sub-module) functions.  Packages are logically related combinations of one or more modules organized into libraries, as a way to distribute the VisionEval code (e.g. HH synthesis including location, income, age, etc.). Each module is assigned to a package.

  - [Modules and Packages](Modules-and-Packages)

### Models
Models consist of a set sequence of modules called in a run script. A model is further customized for a local community by the set of data used from the datastore.

  - [VERPAT](https://github.com/visioneval/VisionEval/tree/master/sources/models/VERPAT)
  - [VERSPM](https://github.com/visioneval/VisionEval/tree/master/sources/models/VERSPM)  
  - [VEState](https://github.com/visioneval/VisionEval/tree/master/sources/models/VE-State)  

### Graphical User Interface and Scenario Viewer
A GUI and scenario viewer (outputs visualizer) that works for the VE models has also been developed.  The GUI and scenario viewer support setting up, running, and viewing multiple scenarios.
  - [VEGUI](https://github.com/visioneval/VisionEval/wiki/VERPAT-Tutorial-Running-the-Model)
  - VEScenarioViewer for [VERPAT](https://htmlpreview.github.io/?https://github.com/VisionEval/VisionEval/blob/master/sources/VEScenarioViewer/verpat.html) and [VERSPM](https://htmlpreview.github.io/?https://github.com/VisionEval/VisionEval/blob/master/sources/VEScenarioViewer/verspm.html)

### Outstanding Issues and Project Progress
The current list of VisionEval todos, feature requests, known issues, etc. is being managed as [Issues](https://github.com/visioneval/VisionEval/issues) within [Project Milestones](https://github.com/visioneval/VisionEval/milestones).  The [Meeting Notes](Meeting-Notes) are also a useful resource.  
