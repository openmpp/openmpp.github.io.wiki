This is the home of the OpenM++ wiki.
It consists mostly of links to other topics, organized into sections.
For a brief description of what OpenM++ can bring to a micro-simulation or agent-based modelling project please see the
[Features](#features) section. Our [Glossary](glossary) contains brief explanations of some of the terms used in this wiki.

#### Quick links
* [Table of Contents](Table-of-Contents)
* [Glossary](Glossary)
* [Contact us](#contact-us)

#### Contents

* [Introduction to OpenM++](#introduction-to-openm)
* [Getting started](#getting-started)
* [Model development](#model-development)
* [Model use](#model-use)
* [Model API and how to run models in cloud](#model-api-and-how-to-run-models-in-cloud)
* [Model scripting](#model-scripting)
* [Docker](#docker)
* [Features](#features)
* *for programmers:* [OpenM++ development](#openm-development)
* *for programmers:* [OpenM++ design](#openm-design)
* *for programmers:* [OpenM++ source code](#openm-source-code)
* [Contact us](#contact-us)

### Introduction to OpenM++

OpenM++ is an open source platform to develop, use, and deploy micro-simulation or agent-based models.
OpenM++ was designed to enable non-programmers to develop simple or complex models.
Click [here](#features) for an overview of OpenM++ features.

[[back to contents]](#contents)

### Getting started

This section describes how to get OpenM++ installed and working on Windows, Linux, or MacOS, for model users or for model developers.
The installation kits include a collection of simple illustrative models.
That same collection of models is also present in the cloud, where it can be accessed from any web browser, with no installation required.
For more information on the OpenM++ cloud collection, please [Contact us](#contact-us).

* [Download OpenM++ for Windows, Linux or MacOS&#8599;](https://github.com/openmpp/main/releases/latest)
* **Windows**: [Quick Start for Model Users](Windows-Quick-Start-User)
* **Windows**: [Quick Start for Model Developers](Windows-Quick-Start-Developer)
* **Linux**: [Quick Start for Model Users](Linux-Quick-Start-User)
* **Linux**: [Quick Start for Model Developers](Linux-Quick-Start-Developer)
* **MacOS**: [Quick Start for Model Users](MacOS-Quick-Start-User)
* **MacOS**: [Quick Start for Model Developers](MacOS-Quick-Start-Developer)
* [Model Run: How to Run the Model](Model-Run-HowTo)

[[back to contents]](#contents)

### Model development

Platform-independent information:

* [Model Development Topics](Model-Development-Topics): A list of topics related to model development in OpenM++

Platform-specific information:

* **Windows**: [Create and Debug Models](Windows-Create-and-Debug-Model)
* **Linux**: [Create and Debug Models](Linux-Create-and-Debug-Model)
* **MacOS**: [Create and Debug Models](MacOS-Create-and-Debug-Model)
* **MacOS**: [Create and Debug Models using Xcode](MacOS-Create-and-Debug-Model-using-Xcode)

*Modgen-specific* information:

* **Modgen**: [Convert case-based model to openM++](Convert-case-based-Model-from-Modgen)
* **Modgen**: [Convert time-based model to openM++](Convert-time-based-Model-from-Modgen)
* **Modgen**: [Convert Modgen models and usage of C++ in openM++ code](Convert-Modgen-models-and-usage-of-cpp)

[[back to contents]](#contents)

### Model use

This section describes how to use a model once built.

* [How To: Set Model Parameters and Get Results](Model-Data-Get-and-Set-Quick-Start)
* [How to get model gata: dbget&#8599;](https://godoc.org/github.com/openmpp/go/dbget)
* [How to copy, import or export model data: dbcopy&#8599;](https://godoc.org/github.com/openmpp/go/dbcopy)
* [Model Run: How model finds input parameters](Model-Run-and-Parameters)
* [Model Output Expressions](Model-Output-Expressions)
* [Model Run Options and ini-file](Model-Run-Options-and-ini-file)
* [OpenM++ ini-file format](Ini-File-Format)

### OpenM++ user interface

* [UI: How to start user interface](Ompp-UI-Start_User-Interface)
* [UI: openM++ user interface](Ompp-UI-User-Interface)
* [UI: Create new or edit existing scenario](Ompp-UI-Create-New-or-Edit-Scenario)
* [UI: Upload input scenario or parameters](Ompp-UI-Upload-Parameter-or-Scenario)
* [UI: Run the Model](Ompp-UI-Run-the-Model)
* [UI: Use ini-files or CSV parameter files](Ompp-UI-Use-Model-Ini-or-Csv-Files)
* [UI: Compare model run results](Ompp-UI-Run-Compare)
* [UI: Aggregate and Compare Microdata](Ompp-UI-Microdata-Aggregate-and-Compare)
* [UI: Filter run results by value](Ompp-UI-Filter-by-value)
* [UI: Disk space usage and cleanup](Ompp-UI-Disk-Space-Cleanup)
* [UI: Copy Model from the Library](Ompp-UI-Copy-Model)
* [Cloud administrator UI](Ompp-UI-cloud-admin)
* [UI Localization: Translation of openM++](Ompp-UI-Localization)

*Modgen-specific* information:

* **Modgen**: [CsvToDat utility](CsvToDat-Utility): Command-line utility to convert CSV parameters to DAT format

[[back to contents]](#contents)

### Model API and how to run models in cloud

The model API provides programmatic access to scenario management, model inputs, model runs, and model outputs.
It is implemented by the OpenM++ `oms` web service, which uses standard JSON to communicate with a controlling application.
The worked examples in [Model scripting](#model-scripting) provide practical illustrations of how to use the model API and the `oms` service to automate an analysis.
Incidentally, the browser-based [OpenM++ user interface](Ompp-UI-User-Interface) uses the model API and the `oms` service for all model-specific operations.
It is also possible to create workspace for model users in cloud using `oms` web-service.

* [Oms: openM++ web-service](Oms-web-service)
* [Oms: openM++ web-service API](Oms-web-service-API)
* [Oms: How to prepare model input parameters](Use-Oms-to-prepare-model-input)
* [Oms: Cloud and model runs queue](Oms-in-cloud)
* [Oms: Cloud and cluster setup](Oms-in-cloud-setup)
* [Documentation and source code: Go library and tools&#8599;](https://godoc.org/github.com/openmpp/go)

[[back to contents]](#contents)

### Model scripting

The topics in this section illustrate model-based analysis in two different scripting environments: Python and R.
The [Model API](#model-api) is used in these environments to create scenarios, run the model iteratively, and retrieve results for graphical presentation in the scripting environment.

* [Use R to save output table into CSV file](Use-R-to-save-table-into-csv)
* [Use R to save output table into Excel](Use-R-to-save-table-into-Excel)
* [Run model from R: simple loop in cloud](Run-Model-from-R-in-cloud)
* [Run RiskPaths model from R: advanced run in cloud](Run-RiskPaths-Model-from-R-in-cloud)
* [Run RiskPaths model in cloud from local PC](Run-RiskPaths-Model-from-local-PC-R-in-cloud)
* [Run model from R and save results in CSV file](Run-RiskPaths-Model-from-R-in-cloud)
* [Run model from R: simple loop over model parameter](Run-Model-from-R)
* [Run RiskPaths model from R: advanced parameters scaling](Run-RiskPaths-Model-from-R)
* [Run model from Python: simple loop over model parameter](Run-Model-from-Python)
* [Run RiskPaths model from Python: advanced parameters scaling](Run-RiskPaths-Model-from-Python)
* [OpenMpp R package documentation&#8599;](https://openmpp.org/r/html/00Index.html)

[[back to contents]](#contents)

### Docker

Docker is a technology used here to quickly replicate preconfigured operating system environments containing OpenM++ functionality.

* [Windows: Use Docker to get latest version of OpenM++](Windows-use-Docker)
* [Linux: Use Docker to get latest version of OpenM++](Linux-use-Docker)
* [RedHat 8: Use Docker to get latest version of OpenM++](RedHat-8-use-Docker)
* [DockerHub: image to run openM++ models&#8599;](https://hub.docker.com/r/openmpp/openmpp-run)
* [DockerHub: image to build latest openM++ version&#8599;](https://hub.docker.com/r/openmpp/openmpp-build)

[[back to contents]](#contents)

### Features

Here is a summary of some OpenM++ features:

*General features*:
* open source: OpenM++ and all components are licensed under the very broad MIT license.
* cross-platform: Model development and use on Windows, Linux, or MacOS.
* standards-based: Uses industry standard formats and technologies.
* zero-footprint: File-based installation requires no elevation of privileges.

*Model developer features*:
* high-level language: Model types, parameters, entities, events, tables, etc. are specified using a compact domain-specific language targeted to microsimulation.
* scalable complexity: From simple 'toy' models to highly complex models.
* modularity: New events and processes can be added to a model in a new module, often with little or no modification to existing modules.
* continuous or discrete time, or a mixture.
* supports multiple versions: Multiple OpenM++ versions can be installed and a single environment variable used to choose among them.
* result compare: Supports rapid comparison of all model outputs during incremental model development.

*Computational features*:
* scalable computation: Designed to scale linearly with population size or replicates when possible, N log N scaling for typical interacting populations.
* grid-enabled, cloud-enabled: Supports MPI for multi-processing to distribute execution of replicates to a small or large computational grid or to the cloud, with automatic result assembly.
* multi-threaded: Supports multi-threading for parallel execution of replicates on desktop or server.
* on-the-fly tabulation: Tables are computed during the simulation, eliminating the need to output voluminous microdata for subsequent tabulation.
* computationally efficient: The model specification is transformed to C++ which is processed by an optimizing C++ compiler to produce a highly efficient executable program.

*Usability features*:
* generated UI: A model-specific UI is generated from the model specification.
* browser-based UI: The UI requires only a browser, and runs on almost any modern browser.
* cloud-enabled: Models can be deployed to a cloud and accessed remotely over the web, from a browser.
* multilingual support: For UI and for model, with real-time language switching

*Analyst features*:
* continuous time tabulation: Powerful but easy to use language constructs to tabulate time-in-state, empirical hazards, transitions counts, state changes, etc.
* replicate support: All tables can have underlying replicate simulations to assess the uncertainty of any cell of any output table. Statistical measures of uncertainty are computed for all cells of all tables.
* automation: Models can be controlled by scripts, eg Python or R.
* import/export: Models and runs can be moved between databases, or to standard formats for upstream preparation of inputs or for downstream analysis of outputs.
* dynamic run control: A computational grid can process runs dynamically to enable whole-model estimation or calibration, with a controlling script reading run results and preparing new runs for execution.

The OpenM++ language is based on the 
[Modgen&#8599;](http://www.statcan.gc.ca/microsimulation/modgen/modgen-eng.htm) language developed at Statistics Canada. With minor modifications to model source code, existing Modgen models can work with either Modgen or OpenM++.

[[back to contents]](#contents)

### OpenM++ development

This section contains technical information for programmers interested in OpenM++ itself, as opposed to model developers or model users. It describes how to set up a programming environment to build and modify OpenM++.

* [Quick Start for OpenM++ Developers](OpenMpp-Quick-Start-OpenM-Developer)
* [Setup Development Environment](OpenMpp-Setup-Development-Environment)
* [2018, June: OpenM++ HPC cluster: Test Lab](OpenMpp-HPC-Test-Lab)
* [Development Notes: Defines, UTF-8, Databases, etc.](OpenMpp-Development-Notes)

[[back to contents]](#contents)

### OpenM++ design

This section contains technical and project information of interest to programmers or system architects.
It dates from the inception and 'alpha' days of the OpenM++ project.
The road map diagram remains somewhat relevant and may be useful for a broad overview of the major components of OpenM++ from the perspective of a programmer or system architect.

**Project Status: production stable since February 2016**

* [2012, December: OpenM++ Design](2012-December-Design)
* [2012, December: OpenM++ Model Architecture, December 2012](2012-December-Design-Model-Architecture)
* [2012, December: Roadmap, Phase 1](2012-December-Roadmap)
* [2013, May: Prototype version](2013-May-Status-Prototype-Version)
* [2013, September: Alpha version](2013-September-Status-Alpha-Version)
* [2014, March: Project Status, Phase 1 completed](2014-March-Status-Phase-1)
* [2016, December: Task List](2016-December-Roadmap-Task-List)
* [2017, January: Design Notes. Subsample As Parameter problem. Completed](2017-January-Design-Notes-Subsample-As-Parameter)

[[back to contents]](#contents)

### OpenM++ source code

This section contains technical information for programmers interested in OpenM++ itself, as opposed to model developers or model users.
It contains links to the OpenM++ source code and to the documentation of that source code.

* [GitHub: Run-time and compiler c++ Source code&#8599;](https://github.com/openmpp/main)
* [Source code documentation: Runtime library&#8599;](https://openmpp.org/libopenm_doxygen/html/index.html)
* [Source code documentation: Compiler&#8599;](https://openmpp.org/omc_doxygen/html/index.html)
* [GitHub: Go library, web-service and db tools Source Code&#8599;](https://github.com/openmpp/go)
* [Source code documentation: Go library and tools&#8599;](https://godoc.org/github.com/openmpp/go)
* [GitHub: openMpp R package&#8599;](https://github.com/openmpp/R)
* [Source code documentation: openMpp R package&#8599;](https://openmpp.org/r/html/00Index.html)
* [GitHub: Source code to build Docker images&#8599;](https://github.com/openmpp/docker)
* [GitHub: OpenM++ UI frontend&#8599;](https://github.com/openmpp/UI)

[[back to contents]](#contents)

### Contact Us

* [OpenM++ web-site&#8599;](https://openmpp.org)
* E-mail: `openmpp dot org at gmail dot com`
* [License, Copyright and Contribution: OpenM++ is Open Source and Free](License-And-Copyright)
* [MIT License&#8599;](https://openmpp.org/LICENSE.txt)
* [OpenM++ on GitHub&#8599;](https://github.com/openmpp)
* [OpenM++ on DockerHub&#8599;](https://hub.docker.com/u/openmpp)

[[back to contents]](#contents)

