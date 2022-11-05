[Home](home) > [Model Development Topics](Model-Development-Topics) > **Microdata Output**

This topic is a WIP describing OpenM++ functionality which has not yet been released.

#### Related topics
* [Model Code](model-code)

#### Topic contents
* [Introduction and outline](#introduction-and-outline) 
* [Quick start](#quick-start) How to build and run a model with event trace capability
* [General information](#general-information) General information

### Introduction and outline

To follow.

[[back to topic contents]](#topic-contents)

### Quick start

Add the following statement to the model source code file `RiskPaths/code/ompp_framework.ompp`:

```cpp
options microdata_output = on;
```

Build the Release version of RiskPaths.  
In Windows, the model executable will be `RiskPaths/ompp/bin/RiskPaths.exe`.  
In Linux, the model executable will be `RiskPaths/ompp-linux/bin/RiskPaths`.  

In the same folder as the RiskPaths executable there may already be a copy of the default model `ini` file `RiskPaths.ini`.
If not create it using your IDE or a text editor such as Notepad.

Edit `RiskPaths.ini` to have the following content:

```ini
[OpenM]
TraceToFile = true

[Parameter]
SimulationCases = 5

[Microdata]
ReportStyle = readable
```


The model log will contain the following warning, which is expected.

```text
Warning : model can expose microdata at run-time with output_microdata = on
```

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

