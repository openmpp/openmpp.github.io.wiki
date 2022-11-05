[Home](home) > [Model Development Topics](Model-Development-Topics) > **Microdata Output**

Topic summary, two sentences max.

#### Related topics
* [Model Code](model-code)

#### Topic contents
* [Introduction and outline](#introduction-and-outline) 
* [Quick start](#quick-start) How to build and run a model with event trace capability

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

The OpenM++ compiler will output the following warning, which is expected.

```text

```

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

[[back to topic contents]](#topic-contents)