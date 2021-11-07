[Home](home) > [Model Development Topics](Model-Development-Topics) > **Population Size and Scaling**

This topic describes ways a model can specify the size of the simulation population, the size of the real-world population represented by the simulation population, and the scaling of table results to the size of the real-world population.

#### Related topics
* [Use Modules](Use-Modules): The `use` statement and supplied library of `use` framework modules

#### Topic contents
* [Introduction](#introduction) 

### Introduction

The following concepts are used in this topic.

Term                           | Explanation
------------------------------ | ----------
run                            | An execution of a model.  A run can consist of one or more independent replicates or subs.
sub/subsample/replicate/member | Synonyms denoting each of the independent simulations which together constitute a run.
case                           | An independent, isolated entity or small collection of related entities such as a family or clan.
case-based model               | A model which simulates, in each replicate, a population of independent, non-interacting cases.
time-based                     | A model which simulates, in each replicate, a population of interacting entities.
simulation population          | The population of entities in a model simulation.
real population                | The real-world population represented by a simulation population.
`use` module                   | A code module supplied with OpenM++ which implements underlying functionality for a model.

An OpenM++ model specifies population size and scaling in different ways depending on what kind of model it is.  For example, a model which creates a synthetic population from multivariate distributions has no intrinsic size whereas a model based on a micro-data file may have its size fixed to the number of observations in that file.

To support different model frameworks OpenM++ includes a library of model source code modules.  Selected modules from this library are incorporated into a model through `use` statements to implement the desired model framework, usually in a model code module named `ompp_framework.ompp`.  For more information, please see the [Use Modules](Use-Modules) topic.

[[back to topic contents]](#topic-contents)

### Population size and scaling for a case-based model

Population size and scaling is specified for a case-based model by selecting a pair of modules from the `use` library, one to determine population size and one to determine population scaling.  For example, the following code fragment from the `ompp_frmaewor.ompp` module for a model specifies that population size is specified for the entire run (as opposed to the a single replicate of a run), and that the results are not scaled.

```cpp
use "case_based/case_based_cases_per_run_exogenous.ompp"; // Specify number of cases as cases per run in parameter SimulationCases
use "case_based/case_based_scaling_none.ompp";  // No population scaling
```

The following table shows the available choices to specify population size for a case-based model:

`use` module      | Description
----------------- | ----------
`case_based_cases_per_member_exogenous.ompp` | The number of cases in a replicate is given the input parameter `CasesPerMember` which is declared in this module.  The number of cases in the run is the product of `CasesPerMember` and the number of replicates specified for the run.
`case_based/case_based_cases_per_run_exogenous.ompp` | The number of cases for the entire run is given by the input parameter `SimulationCases` which is declared in this module.  The cases are evenly divided among the replicates specified for the run.
`case_based_cases_per_member_endogenous.ompp` | The number of cases for simulation member is set endogenously in the derived parameter `CasesPerMember`, which is declared by this module. `CasesPerMember` is set by a `PreSimulation` function in model code.  `CasesPerMember` might, for example, be set to the number of observations in a micro-data input file.  The cases are evenly divided among the replicates specified for the run.
`case_based_cases_per_run_endogenous.ompp` | The number of cases for the entire run is set endogenously in the derived parameter `SimulationCases`, which is declared by this module. `SimulationCases` is set by a `PreSimulation` function in model code.  `SimulationCases` might, for example, be set to the number of observations in a micro-data input file.  The cases are evenly divided among the replicates specified for the run.  Model code might allocate the observations in the micro-data file to each of the members of the run.



[[back to topic contents]](#topic-contents)

### Population size and scaling for a time-based model


[[back to topic contents]](#topic-contents)


