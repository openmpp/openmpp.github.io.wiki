### Step by Step

* Download desktop version zip archive: [openmpp_win_YYYYMMDD.zip binary files and source code](https://github.com/openmpp/main/releases/latest)
* Extract zip archive to C:\SomeDir\
* Build the example RiskPaths model and run the Default scenario
  * Open C:\SomeDir\models\RiskPaths\RiskPaths-ompp.sln using Visual Studio 2019
  * 'Rebuild' in Visual Studio 2019 to build the model and run the Default scenario
  * (optional) Enable in project Properties -> OpenM++ -> "Run scenario after build" to examine model run results
  * (optional) Enable "Export model run results into csv files" to create CSV files containing values of model parameters and output tables
  * (optional) Enable "Open model web UI" to modify parameters, run the model and view model results
* (optional) set the OM_ROOT environment variable to enable model development from any directory
  * Open a Command Prompt window
  * type the command `setx OM_ROOT C:\SomeDir`
* How to: [create and debug models on Windows](Windows-Create-and-Debug-Model)

#### OpenM++ Models: desktop? clusters? MPI?

It is recommended to start from desktop version of openM++. 

You need to use cluster version of openM++ to run the model on multiple computers in your network, in cloud or HPC cluster environment. 
OpenM++ is using [MPI](http://www.open-mpi.org/) to run the models on multiple computers. 
Please check [Model Run: How to Run the Model](Model-Run-HowTo) page for more details.

### Build on Windows

Tested platforms:
* Windows 7 (64 and 32 bits),  Windows 10, 2016 (64 bit)
* Visual Studio 2019, including Community Edition
* (optional) Microsoft MPI SDK Redistributable Package

_Note: It does work on any Windows 7 and above or 2008R2 and above, 32 and 64 bits, we just simply not testing it regualry on every possible Windows version._

### Build debug version of the model

You can use any of test models solution, except of modelOne, as starting point to develop your own model. Below we are using NewCaseBased model as example.

To build and run **debug version** of the model use desktop (non-MPI) version of openM++:

* download and unzip [openmpp_win_YYYYMMDD.zip Windows desktop binaries](https://github.com/openmpp/main/releases/latest) into C:\SomeDir\
* build Debug version of the model using solution: `C:\SomeDir\models\NewCaseBased\NewCaseBased-ompp.sln`
* (optional) Rebuild the model and run it:
  * go to menu: Project -> Properties -> Configuration Properties -> OpenM++
  * change: Run Options -> Run the scenario after build -> Yes
  * Rebuild project

At bottom Output window of Visual Studio you will see something like:
```plaintext
1>Model.vcxproj -> C:\SomeDir\models\NewCaseBased\ompp\bin//NewCaseBasedD.exe
1>2017-06-06 18:21:08.0092 NewCaseBased
1>2017-06-06 18:21:08.0160 Run: 102
1>2017-06-06 18:21:08.0163 Get fixed and missing parameters
1>2017-06-06 18:21:08.0166 Get scenario parameters
1>2017-06-06 18:21:08.0172 Sub-value 0
1>2017-06-06 18:21:08.0175 compute derived parameters
1>2017-06-06 18:21:08.0177 Initialize invariant entity data
1>2017-06-06 18:21:08.0180 Member=0 simulation progress=0%
........
1>2017-06-06 18:21:08.0688 member=0 write output tables - finish
1>2017-06-06 18:21:08.0697 Writing Output Tables Expressions
1>2017-06-06 18:21:08.0727 Done.
1>Done building project "Model.vcxproj".
======= Build: 1 succeeded, 0 failed, 0 up-to-date, 0 skipped =======
```

![Visual Studio Model Project Properties](./images/visual_studio/visual_studio_model_props_2020_08_25.png "Visual Studio Model Project Properties")

**If you getting build error MSB8036:**
```plaintext
C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\Common7\IDE\VC\VCTargets\Platforms\Win32\PlatformToolsets\v141\Toolset.targets(34,5): 
error MSB8036: The Windows SDK version 10.0.14393.0 was not found. 
Install the required version of Windows SDK or change the SDK version in the project property pages or by right-clicking the solution and selecting "Retarget solution".
```
then do one of:
* "Retarget solution"
* use Visual Studio 2019 
* install Windows 8.1 SDK and UCRT SDK:

![Install Windows 8.1 SDK](./images/visual_studio/vc2017_win_sdk81_20170503.png "Install Windows 8.1 SDK")

### Build cluster version of the model to run on multiple computers over network

Make sure you have latest version of [Microsoft MPI SDK and MPI Redistributable](https://docs.microsoft.com/en-us/message-passing-interface/microsoft-mpi) installed. 

* download and unzip [openmpp_win_mpi_YYYYMMDD.zip Windows cluster binaries](https://github.com/openmpp/main/releases/latest) into C:\AnyDir\. 
Please notice name of cluster version archive has **_mpi_** in it, i.e. `openmpp_win_mpi_20180205.zip`.
* use Notepad to open `C:\AnyDir\models\NewCaseBased\Model.props` and make sure you have:
```xml
........
  <GRID_COMPUTING>MPI</GRID_COMPUTING>
........
```
* open model solution: `C:\AnyDir\models\NewCaseBased\NewCaseBased-ompp.sln`
* make sure you Release Configuration selected to build
* build model solution

_Note: you can build Debug version of the model and run it on cluster, but actual debuging on cluster is far from being trivial._
