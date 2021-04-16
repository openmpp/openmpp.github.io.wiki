### OpenM++: open source microsimulation platform

OpenM++ is an open source microsimulation platform inspired by and compatible with [Modgen](http://www.statcan.gc.ca/microsimulation/modgen/modgen-eng.htm). 
OpenM++, compared to its closed source predecessor, has many advantages like portability, scalability and open source. 
It is **not** a copy of Modgen, but rather a new, functionally equivalent implementation of the publicly available specification of the Modgen language. 
OpenM++ does not depend on Modgen, does not use Modgen and does not share any source code with Modgen. 
On the other hands, you can compile and run Modgen models by using OpenM++.

### Getting Started

* [Download OpenM++ for Windows, Linux or MacOS](https://github.com/openmpp/main/releases/latest)
* **Windows**: [[Quick Start for Model Users|Windows-Quick-Start-User]]
* **Windows**: [[Quick Start for Model Developers|Windows-Quick-Start-Developer]]
* **Linux**: [[Quick Start for Model Users|Linux-Quick-Start-User]]
* **Linux**: [[Quick Start for Model Developers|Linux-Quick-Start-Developer]]
* **MacOS**: [[Quick Start for Model Users|MacOS-Quick-Start-User]]
* **MacOS**: [[Quick Start for Model Developers|MacOS-Quick-Start-Developer]]
* [[Model Run: How to Run the Model|Model-Run-HowTo]]

### Using OpenM++

* [[How To: Set Model Parameters and Get Results|Model-Data-Get-and-Set-Quick-Start]]
* **Windows**: [[Create and Debug Models|Windows-Create-and-Debug-Model]]
* **Linux**: [[Create and Debug Models|Linux-Create-and-Debug-Model]]
* **MacOS**: [[Create and Debug Models|MacOS-Create-and-Debug-Model|]]
* **Modgen**: [[Convert case-based model to openM++|Convert-case-based-Model-from-Modgen]]
* **Modgen**: [[Convert time-based model to openM++|Convert-time-based-Model-from-Modgen]]
* [[Model Run: How model finds input parameters|Model-Run-and-Parameters]]
* [Model Data Import-Export: How to Use dbcopy](https://godoc.org/github.com/openmpp/go/dbcopy)
* [[Model Run Options and ini-file|Model-Run-Options-and-ini-file]]
* [[OpenM++ Compiler (omc) Run Options|Omc-Run-Options]]
* [[Model Localization: Translation of model messages|Model-Localization]]
* [[Model Output Expressions|Model-Output-Expressions]]
* [[Ompp-UI: openM++ user interface|Ompp-UI-User-Interface]]
* [[Ompp-UI Localization: Translation of openM++ UI|Ompp-UI-Localization]]

### How to Use OpenM++ from other software: JSON web-service and Go

* [[Oms: openM++ web-service|Oms-web-service]]
* [[Oms: openM++ web-service API|Oms-web-service-API]]
* [[Oms: How to prepare model input parameters|Use-Oms-to-prepare-model-input]]
* [Documentation and source code: Go library and tools](https://godoc.org/github.com/openmpp/go)

### Using OpenM++ from Python and R

* [[Run model from Python: simple loop over model parameter|Run-Model-from-Python]]
* [[Run RiskPaths model from Python: advanced parameters scaling|Run-RiskPaths-Model-from-Python]]
* [[Run model from R: simple loop over model parameter|Run-Model-from-R]]
* [[Run RiskPaths model from R: advanced parameters scaling|Run-RiskPaths-Model-from-R]]
* [OpenMpp R package documentation](https://openmpp.org/r/html/00Index.html)

### OpenM++ Docker images

* [[Windows: Use Docker to get latest version of OpenM++|Windows-use-Docker-to-get-latest-version]]
* [[Linux: Use Docker to get latest version of OpenM++|Linux-use-Docker-to-get-latest-version]]
* [[CentOS 8: Use Docker to get latest version of OpenM++|CentOS-8-use-Docker-to-get-latest-version]]
* [[CentOS 7: Use Docker to get latest version of OpenM++|CentOS-7-use-Docker-to-get-latest-version]]
* [DockerHub: image to run openM++ models](https://hub.docker.com/r/openmpp/openmpp-run)
* [DockerHub: image to build latest openM++ version](https://hub.docker.com/r/openmpp/openmpp-build)

### OpenM++ Development

* [[Quick Start for OpenM++ Developers|Quick-Start-OpenM-Developer]]
* [[Setup Development Environment|Setup-Development-Environment]]
* [[OpenM++ ini-file format|Ini-File-Format]]
* [[OpenM++ HPC cluster: Test Lab|HPC-Test-Lab]]
* [[Development Notes: Defines, UTF-8, Databases, etc.|Development-Notes]]

### OpenM++ Design, Roadmap and Status

**Project Status: production stable since February 2016**

* [[OpenM++ Design|Design]]
* [[OpenM++ Model Architecture|Model-Architecture]]
* [[Roadmap: Phase 1, December 2012|Roadmap-2012-December]]
* [[Prototype version: May 2013|Prototype-Version-2013-May]]
* [[Alpha version: September 2013|Alpha-Version-2013-September]]
* [[Project Status: Phase 1 completed, March 2014|Status-2014-March]]
* [[Task List: December 2016|Task-List-2016-December]]
* [[Design Notes, January 2017: Subsample As Parameter problem. Completed|Design-Notes-on-Subsample-As-Parameter-problem]]

### OpenM++ Source Code

* [GitHub: Run-time and compiler c++ Source code](https://github.com/openmpp/main)
* [Source code documentation: Runtime library](https://openmpp.org/libopenm_doxygen/html/index.html)
* [Source code documentation: Compiler](https://openmpp.org/omc_doxygen/html/index.html)
* [GitHub: Go library, web-service and db tools Source Code](https://github.com/openmpp/go)
* [Source code documentation: Go library and tools](https://godoc.org/github.com/openmpp/go)
* [GitHub: openMpp R package](https://github.com/openmpp/R)
* [Source code documentation: openMpp R package](https://openmpp.org/r/html/00Index.html)
* [GitHub: Source code to build Docker images](https://github.com/openmpp/docker)
* [GitHub: OpenM++ UI frontend](https://github.com/openmpp/UI)

### Contact Us

* [OpenM++ web-site](https://openmpp.org)
* E-mail: openmpp <dot> org <at> gmail <dot> com
* [[License, Copyright and Contribution: OpenM++ is Open Source and Free|License-And-Copyright]]
* [MIT License](https://openmpp.org/LICENSE.txt)
* [OpenM++ on GitHub](https://github.com/openmpp)
* [ OpenM++ on DockerHub](https://hub.docker.com/u/openmpp)
