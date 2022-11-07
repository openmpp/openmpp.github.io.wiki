[Home](home) > [Model Development Topics](Model-Development-Topics) > **Microdata Output**

This topic describes model microdata output from a model developer perspective.
Please note that this is a WIP and that some aspects of microdata output are may be incomplete at this time.

#### Related topics
* [Model Code](model-code)

#### Topic contents
* [Introduction and outline](#introduction-and-outline) 
* [Quick start](#quick-start) How to build and run a model with microdata output capability
* [General information](#general-information) General information

### Introduction and outline

A model with microdata output enabled can output values of entity attributes during a run for later use.

Microdata output is controlled by run-time settings, build-time settings, and model code.

Run-time settings specify which attributes (if any) are output during a run.
If a model is enabled for microdata output by build-time settings, all attributes are available for selection at run-time without rebuilding the model.

Build-time settings enable a model to output microdata.
Model code together with build-time settings determine when microdata output occurs during the simulation of an entity.

Microdata output is normally written to the model database.
After a run completes, the OpenM++ `dbcopy` utility can extract microdata from the model database for downstream processing.
Future OpenM++ functionality will allow tabulation of run microdata previously saved in the model database, including micro-level comparison operations between runs.

A build-time setting causes model microdata to be output in `csv` format to the run trace file instead of to the run database.
This setting is targeted to model developers and is used in examples in this topic.

[Quick Start](#quick-start) shows how to build a model with microdata output capability and how to enable that capability in a model run.
[General Information](#general-information) about microdata output.

[[back to topic contents]](#topic-contents)

### Quick start

This subtopic contains the following sections.

* [1. Build model with microdata output capability](#1-build-model-with-microdata-output-capability) 
* [2. Create model `ini` file with microdata output options](#2-modify-model-ini-file-with-microdata-output-options) 
* [3. Run model using microdata output](#3-run-model-using-microdata-output) 

[[back to topic contents]](#topic-contents)

#### 1. Build model with microdata output capability

Add the following statement to the model source code file `RiskPaths/code/ompp_framework.ompp`:

```cpp
options microdata_output = on;
```

Build the Release version of RiskPaths.  
In Windows, the model executable will be `RiskPaths/ompp/bin/RiskPaths.exe`.  
In Linux, the model executable will be `RiskPaths/ompp-linux/bin/RiskPaths`.  

[[back to quick start]](#quick-start)  
[[back to topic contents]](#topic-contents)

#### 2. Modify model `ini` file with microdata output options

In the same folder as the RiskPaths executable there may already be a copy of the default model `ini` file `RiskPaths.ini`.
If not create it using your IDE or a text editor such as Notepad.

Edit `RiskPaths.ini` to have the following content:

```ini
[OpenM]
TraceToFile = true

[Parameter]
SimulationCases = 5

[Microdata]
Person = case_seed, age, union_status
```

[[back to quick start]](#quick-start)  
[[back to topic contents]](#topic-contents)

#### 3. Run model using microdata output

Launch the model in its `bin` directory using the `ini` file created in the previous step, being sure to also specify the `OpenM.IniAnyKey` option.

```
RiskPaths -ini RiskPaths.ini -OpenM.IniAnyKey true
```

In Windows you can run the Release version of RiskPaths from inside Visual Studio as follows:  
* `Solution Configurations` to `Release`  and `Solution Platforms` to `x64`   
* `Project Properties > Configuration Properties > Debugging > Command Arguments` to  
`-ini RiskPaths.ini -OpenM.IniAnyKey true`  
* `Project Properties > Configuration Properties > Debugging > Working Directory` to `$(TargetDir)`  
* To launch the model, do `Debug > Start without debugging` or Press `Ctrl-F5`.

After the model runs the trace file `RiskPaths.trace.txt` should be present in the model `bin` directory and look like this:

```
Under construction
```

The model log will contain the following warning, which is expected.

```text
Warning : model can expose microdata at run-time with output_microdata = on
```

[[back to quick start]](#quick-start)  
[[back to topic contents]](#topic-contents)

### General information

A model built with microdata output enabled will output the following warning to the log whenever it is run:

```
 Warning : model can expose microdata at run-time with microdata_output = on
```

If this is not a concern, for example the model generates a synthetic population, this warning can be disabled by the following statement:

```cpp
options microdata_output_warning = off;
``` 

Some entity attributes are created by the OpenM++ compiler to implement model functionality.
For example, if an entity table has a filter, an identity attribute is created to implement it.
These internal generated attributes are normally hidden but they can be made visible by the following statement:

```cpp
options all_attributes_visible = on;
```

[[back to topic contents]](#topic-contents)

