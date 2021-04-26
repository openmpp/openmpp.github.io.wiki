### Overview

OpenM++ provides superset of Modgen language specification and therefore able to compile Modgen source files. Conversion from Modgen include following:

* Make sure you are done with: [[Windows: Quick Start for Model Developers|Windows-Quick-Start-Developer]]
* Clone existing openM++ case-based model, for example: NewCaseBased
* Rename model directory and solution to YourModelName, for example: RiskPaths
* Replace NewCaseBased *.mpp modules with your model RiskPaths *.mpp files and inspect your code for any quirks (often none)
* Replace NewCaseBased *.dat parameter data with your model RiskPaths *.dat files
* Open Visual Studio, build the model and fix errors if necessary
* Run the model and verify simulation results

Below is step-by-step example how to convert RiskPaths model from Modgen 12.1 to openM++.

[[/images/convert_to_ompp_riskpaths/to_ompp_1_RiskPaths_2020_04_07.png|alt=Convert Modgen RiskPaths to openM++|Convert Modgen RiskPaths to openM++]]

### Clone existing openM++ model

As starting point please copy one of openM++ sample models, for case-based model we can start from NewCaseBased.

[[/images/convert_to_ompp_riskpaths/to_ompp_2_RiskPaths_copy_NewCaseBased_2020_04_07.png|alt=Copy existing NewCaseBased model|Copy existing NewCaseBased model]]

### Rename model directory and solution

Rename directory and model solution into `YourModelName.sln`:
* rename `NewCaseBased - Copy` directory into `RiskPaths`
* rename `NewCaseBased-ompp.sln` into `RiskPaths-ompp.sln`
* (optional) rename `NewCaseBased-modgen.sln` into `RiskPaths-modgen.sln`

''Note: It is not required to use model name as directory name and solution name, but it is openM++ convention and significantly simplifies model maintenance.''

[[/images/convert_to_ompp_riskpaths/to_ompp_3_RiskPaths_rename_2020_04_07.png|alt=Rename directory and projects from NewCaseBased to RiskPaths|Rename directory and projects from NewCaseBased to RiskPaths]]

### Replace sample model *.mpp modules with your model *.mpp files

Delete NewCaseBased *.mpp modules and copy your model substantive *.mpp files instead. For complex models with long maintenance history it may be not always easy to understand what *.mpp files are "substantive" and you may need to repeat this step multiple times. 

It is also rare, but possible for some *.mpp modules to contain special quirky code in order to overcome issues in old version of Modgen or c++. Please inspect your code and adjust it, if necessary, to comply with c++17 standard.

[[/images/convert_to_ompp_riskpaths/to_ompp_4_RiskPaths_copy_mpp_2020_04_07.png|alt=Replace NewCaseBased modules with your model modules|Replace NewCaseBased modules with your model modules]]

[[/images/convert_to_ompp_riskpaths/to_ompp_5_RiskPaths_copy_mpp_done_2020_04_07.png|alt=RiskPaths *.mpp modules|RiskPaths *.mpp modules]]

### Replace sample model parameter data with your model *.dat files

For our example we need to:
* delete NewCaseBased `parameters/Default/PersonCore.dat` and `parameters/Default/scenario_info.odat`
* copy `Base(RiskPaths).dat` 
* (optional) rename it into `RiskPaths.dat`

For complex models it is also possible to have `Fixed` parameters data.
Please copy it into `parameters/Fixed/` sub-folder.

[[/images/convert_to_ompp_riskpaths/to_ompp_6_RiskPaths_copy_dat_2020_04_07.png|alt=Copy RiskPaths parameters data|Copy RiskPaths parameters data]]

[[/images/convert_to_ompp_riskpaths/to_ompp_7_RiskPaths_mv_dat_2020_04_07.png|alt=RiskPaths default parameters data|RiskPaths default parameters data]]

### Open Visual Studio solution and build the model

Open `RiskPaths-ompp.sln` solution in Visual Studio and build the model, fix errors, if necessary ''(I wish you have none)''.

[[/images/convert_to_ompp_riskpaths/to_ompp_8_RiskPaths_build_Model_2020_04_07.png|alt=Build RiskPaths model|Build RiskPaths model]]

### Run the model and verify simulation results

Last, but obviously very important step, is to run the model and compare Modgen and openM++ simulation results.

Check `parameters/Default/Framework.odat` values:
```cpp
parameters {
  int SimulationSeed = 16807;
  long long SimulationCases = 5000;
};
```
and adjust number of simulation cases if required, re-build the model to update `SimulationCases` value in `RiskPaths.sqlite` model database.

You can run openM++ model from command line, or from Visual Studio by changing `Project -> Properties -> OpenM++ -> Run Options`:

[[/images/convert_to_ompp_riskpaths/to_ompp_9_RiskPaths_build_props_2020_04_07.png|alt=Project properties to run the model and open UI|Project properties to run the model and open UI]]

It is possible to open model run results in openM++ UI (beta version) to examine model parameters and output results:

[[/images/convert_to_ompp_riskpaths/to_ompp_10_RiskPaths_UI_2020_04_07.png|alt=RiskPaths run results in openM++ UI|RiskPaths run results in openM++ UI]]

