### What do you need

* Download: [latest binary files and source code](https://github.com/openmpp/main/releases/latest)
* Documentation: [MacOS Quick Start for Developers](MacOS-Quick-Start-Developer)

### Prerequisites

* Tested on: MacOS 10.15 Catalina And Big Sur >= 11.1.
* Install Xcode and command line developer tools, if not installed already by Xcode: `xcode-select --install`.
* (optional) Install Visual Studio Code for cross-platform development: [MacOS: Install VSCode](MacOS-Quick-Start-Developer#install-vscode)
* Check if clang, make and sqlite3 are installed on your computer:

```bash
g++ --version
....
Apple clang version 11.0.0 (clang-1100.0.33.12)

make --version
....
GNU Make 3.81

sqlite3 --version
....
3.28.0 2019-04-15 14:49:49
```

* Download and unpack latest openM++ release using Safari or curl:
```bash
curl -L -o om.tar.gz https://github.com/openmpp/main/releases/download/v1.6.0/openmpp_mac_20200621.tar.gz
tar xzf om.tar.gz
```

#### MacOS security issue

**Make sure you are using tight security settings on your Mac and antivirus software, if necessary. We are trying our best to keep development machines clean, but cannot provide any guarantee.**

On Big Sur it is very likely to get an security error when you are trying to run any downloaded executable:

![OpenM++ executable is blocked by MacOS](./images/macos_security_1_alert_2021_03_12.png "OpenM++ executable is blocked by MacOS")

* please reply "Cancel" to that question (click "Cancel" button). 
* remove quarantine attribute from openM++ installation directory, for example:
```bash
xattr -r -d com.apple.quarantine ~/openmpp_mac_20200621
```

### Create new Model

* create new directory for your model under models sub-folder: `models/MyModel`
**Please note:** It is recommended (not required) to have directory name exactly the same as model name.
* copy other test model makefile into your model folder, copy your model files and data files:
```bash
cd openmpp_mac_20200621/models/
mkdir MyModel
cd MyModel
cp ../NewCaseBased/makefile .
mkdir code
cp ~/my_model_sources/*mpp code
cp ~/my_model_sources/*.cpp code
cp ~/my_model_sources/*.h code
mkdir -p parameters/Default
cp ~/my_model_data/*dat parameters/Default
```

* build your model:
```bash
make all publish
```

* run the model:
```bash
cd ompp-mac/bin
./MyModelD
cd ..
```

* you can also build and run the model using make:
```bash
make all publish run
```

### Create multiple input sets of parameters (multiple scenarios)

In example above we were creating only one "Default" scenario for our model from *.dat files in `parameters/Default` directory. It is also possible to create multiple input sets of parameters (multiple scenarios) when you are building the model:
```bash
make SCENARIO_NAME=Default,Other OMC_SCENARIO_PARAM_DIR=parameters/Default,parameters/SomeOther all publish
```
Above command will create two input sets of parameters:
* scenario "Default" from *.dat, *.odat, *.csv and *.tsv files in parameters/Default directory
* scenario "Other" from *.csv and *.tsv files in parameters/SomeOther directory

**Please notice:** additional scenario directory can contain only CSV or TSV files and not .dat or .odat files.

To find out more about CSV and TSV parameter files please read: [How to use CSV or TSV files for input parameters values](Omc-Run-Options#how-to-use-csv-or-tsv-files-for-input-parameters-values)

### Use AddressSanitizer to catch memory violation bugs

There is an excellent [AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html) tool which allow to catch most of memory violation bugs.
For example:
```cpp
int x[10];
int main (int argc, char ** argv)
{
    x[20] = 20;  // error: global buffer overflow
    ........
}
```

It is not recommended to use AddressSanitizer in production, it slows down model code execution approximately by 70% and double memory usage.
For that reason openM++ binary release does not enable AddressSanitizer by default
and you will need to re-build openM++ run-time libraries to use it for your models testing.

To enable AddressSanitizer for your developement do:
* unpack openM++ release in separate folder, for example: `~/openmpp-asan`. It is not recommended to use it in your main development folder
* re-build openM++ run-time library:
```bash
cd ~/openmpp-asan
rm -rf lib
rm -rf build

cd openm
make USE_ASAN=1 libopenm
make USE_ASAN=1 RELEASE=1 libopenm
```
* rebuild your model with AddressSanitizer, for example if your model name is `RiskPaths` you can build Debug and Release model versions by:
```bash
cd ~/ompp-main/models/RiskPaths
make clean-all
make USE_ASAN=1 all publish
make USE_ASAN=1 RELEASE=1 all publish
```
* and now you can run Debug or Release version of your model:
```bash
cd ompp-mac/bin
./RiskPathsD
./RiskPaths
```
Please notice, Debug version of the model executable is always significantly slower than Release. 
It is recommended to prepare smaller version of your test scenario to run it with Debug model.
Or, maybe adjust some parameters from default scenario, for example:
```bash
cd ompp-mac/bin
./RiskPathsD -Parameter.SimulationCases 1234
```


## How to use Xcode

### Create Xcode project for new Model

Copy model Xcode project files into your new "MyModel" directory, for example:
```bash
cd ~/openmpp_mac_20200621
cp -pr Xcode/Model.* models/MyModel/
```

Start Xcode and open `~/openmpp_mac_20200621/models/MyModel/Model.xcworkspace`:

![Open model workspace](./images/xcode/xcode_1_open_model_workspace_2020_05_20.png "Open model workspace")

Rename model Project -> Targets -> click twice on target name -> and rename to MyModel

![Rename model target to actual model name](./images/xcode/xcode_2_set_model_name_1_target_2020_05_20.png "Rename model target to actual model name")

Rename model scheme using menu: Product -> Scheme -> Manage Schemes... -> click twice on "Model" scheme -> and rename to MyModel

![Rename model product scheme to actual model name](./images/xcode/xcode_2_set_model_name_2_scheme_2020_05_20.png "Rename model product scheme to actual model name")

Add your model source code from `MyModel/code` folder:

![Add model source code to Xcode project](./images/xcode/xcode_3_add_model_code_1_2020_05_20.png "Add model source code to Xcode project")

![Add model source code to Xcode project](./images/xcode/xcode_3_add_model_code_2_2020_05_20.png "Add model source code to Xcode project")

Make sure your model scheme selected by using menu: Product -> Scheme -> MyModel:

![Select model scheme](./images/xcode/xcode_4_product_scheme_model_2020_05_20.png "Select model scheme")

Build your model:

![Build model by Xcode](./images/xcode/xcode_5_build_model_2020_05_20.png "Build model by Xcode")

(Optional) Build the model with multiple scenarios:
* edit `Xcode-src/Model.xcconfig` and to specify additional scenario names and input directories, separated by comma. For example:
 * `SCENARIO_NAME = Default,Other`
 * `OMC_SCENARIO_PARAM_DIR = $(SRCROOT)/parameters/Default,$(SRCROOT)/parameters/SomeOther`

![Build model with multiple scenarios](./images/xcode/xcode_multiple_scenarios_2020_07_30.png "Build model with multiple scenarios")

### Debug openM++ Model using Xcode ### 

Start Xcode and open your model workspace, for example: `~/openmpp_mac_20200621/models/MyModel/Model.xcworkspace`

![Open model workspace using Xcode](./images/xcode/xcode_1_open_model_workspace_2020_05_20.png "Open model workspace using Xcode")

Use menu to select your model scheme: Product -> Scheme -> MyModel:

*Known issue:*
*Xcode UI may not update check mark on selected scheme. To fix it go to Product -> Scheme -> Manage Schemes... and use mouse to drag any scheme to move it up or down.*

![Select model scheme](./images/xcode/xcode_4_product_scheme_model_2020_05_20.png "Select model scheme")

(Optional) If you want to set breakpoints in any*.mpp or *.ompp files then tell to Xcode it is "C++ Source" file(s):

![Set model source files type as c++](./images/xcode/xcode_7_debug_breakpoint_2020_05_20.png "Set model source files type as c++")

Run and debug your openM++ model:

![Debug model using Xcode](./images/xcode/xcode_6_debug_riskpaths_2020_05_20.png "Debug model using Xcode")

To inspect model parameters go to Debug Area and Add Expression:

![View RiskPaths model parameters in Xcode](./images/xcode/xcode_mac_debug_parameter_value_2020_08_12.png "View RiskPaths model parameters in Xcode")

### Start model UI on MacOS from Xcode

To start model UI after build completed please change `Model.xcconfig` variable `START_OMPP_UI` to "1" or "true" or "yes" (case-sensitive)

![Change model config to start UI from XCode](./images/xcode/xcode_8_config_ui_open_2020_06_12.png "Change model config to start UI from XCode")

![Run RiskPaths model UI from Xcode](./images/xcode/xcode_9_model_ui_2020_06_19.png "Run RiskPaths model UI from Xcode")

## How to use Visual Studio Code

### Build openM++ models using VSCode

**Prerequisites:**
* install Visual Studio Code and configure it for openM++ model development: [MacOS: Install VSCode](MacOS-Quick-Start-Developer#install-vscode)
* follow steps described above to [create new model](MacOS-Create-and-Debug-Model#create-new-model)

*Note: In example below we are using RiskPaths demo model, please replace "RiskPaths" with your actual model name.*

Start VSCode and use menu to File -> Open... -> ~/openmpp_mac_20200621/models/RiskPaths:

![Open model folder using VSCode](./images/vscode/vscode_4_open_model_folder_2020_06_23.png "Open model folder using VSCode")

Configure build tasks by using menu: Terminal -> Configure Tasks... 

![Configure model build tasks](./images/vscode/vscode_5_configure_task_1_2020_06_23.png "Configure model build tasks")

![Configure model build tasks](./images/vscode/vscode_5_configure_task_2_2020_06_23.png "Configure model build tasks")

```js
{
    // See https://go.microsoft.com/fwlink/?LinkId=733558
    // for the documentation about the tasks.json format
    "version": "2.0.0",
    "tasks": [
        {
            "label": "build-RiskPaths",
            "type": "shell",
            "command": "make all publish",
            "problemMatcher": "$gcc",
            "group": {
                "kind": "build",
                "isDefault": true
            },
            "dependsOrder": "sequence",
            "dependsOn": [
                "build-libopenm",
                "stop-ui-RiskPaths"
            ]
        },
        {
            "label": "start-ui-RiskPaths",
            "type": "shell",
            "command": "../start-ompp-ui-mac.sh",
            "problemMatcher": []
        },
        {
            "label": "stop-ui-RiskPaths",
            "type": "shell",
            "command": "../stop-ompp-ui-mac.sh",
            "problemMatcher": []
        },
        {
            "label": "clean-RiskPaths",
            "type": "shell",
            "command": "make clean-all",
            "group": "build",
            "problemMatcher": []
        },
        {
            "label": "build-libopenm",
            "type": "shell",
            "command": "make libopenm",
            "options": {
                "cwd": "../../openm"
            },
            "problemMatcher": "$gcc",
            "group": "build"
        }
    ]
}
```

**Note** Model build task `make all publish run` does:
* create model executable
* copy model SQLite database file into `ompp-mac/bin` "publish" folder
* run the model
If you don't want to run model during the build then use: `make all publish`.

To build and run your model please use menu: Terminal -> Run Build Task...

![Run model build task](./images/vscode/vscode_6_run_build_task_2020_06_23.png "Run model build task")

### Debug openM++ model using VSCode

Create your model debug configuration by using menu Run -> Add Configuration...

![Add model debug configuration](./images/vscode/vscode_7_create_debug_launch_json_2020_06_23.png "Add model debug configuration")

```js
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "debug RiskPaths",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/ompp-mac/bin/RiskPathsD",
            "args": [],
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}/ompp-mac/bin",
            "environment": [
              { "name": "OM_RiskPaths", "value": "${workspaceFolder}" }
            ],
            "externalConsole": false,
            "MIMode": "lldb"
        }
    ]
}
```

Start model debugging by using menu Run -> Start Debugging or as shown below:

![Start model debug under VSCode](./images/vscode/vscode_8_start_model_debug_2020_06_23.png "Start model debug under VSCode")

Set breakpoint(s):
* open any model.ompp or *.mpp file and put breakpoint in it
* (optional) RunSimulation entry point using File -> Open File... -> use/case_based/case_based_common.ompp -> RunSimulation() 
* (optional) `main()` entry point: File -> Open File... -> openm/libopenm/main.cpp 

![Set model breakpoints in VSCode](./images/vscode/vscode_9_set_model_breakpoint_2020_06_23.png "Set model breakpoints in VSCode")

To inspect model parameters add Watch variable:

![View RiskPaths model parameters in VSCode](./images/vscode/vs_code_mac2_debug_parameter_value_2020_08_12.png "View RiskPaths model parameters in VSCode")

### Start model UI on MacOS from VSCode

To start model UI from VSCode use menu: Terminal -> Run Tasks... -> start-ui-RiskPaths

To stop backgound `oms` web-service after you done with model UI use: Terminal -> Run Tasks... -> stop-ui-RiskPaths

![Start model UI from VSCode](./images/vscode/vscode_10_model_ui_1_2020_06_23.png "Start model UI from VSCode")

![Start model UI from VSCode](./images/vscode/vscode_10_model_ui_2_2020_06_23.png "Start model UI from VSCode")

### Model run options ### 

As described at [Linux Quick Start for Model Users](MacOS-Quick-Start-User) you can run the model with different options.
For example, you can calculate 8 sub-values (a.k.a. sub-samples, members, replicas), use 4 threads and simulate 8000 cases:
```
./RiskPathsD -OpenM.SubValues 8 -OpenM.Threads 4 -Parameter.SimulationCases 8000
```
You can supply run options as model command line arguments or by using model.ini file:
```ini
[OpenM]
SubValues = 8
Threads = 4

[Parameter]
SimulationCases=8000
```
```
./RiskPathsD -ini RiskPathsD.ini
```

There are two possible ways to use model ini-file with Visual Studio Code:

* by adding `-ini RiskPaths.ini` command line argument to model executable. Go to menu -> Run -> Open Configurations and edit `launch.json` at `"program"` line:
```js
{
    // .... .... ....
    "program": "${workspaceFolder}/ompp-linux/bin/RiskPathsD -ini RiskPaths.ini",
    // .... .... ....
}
```

* by adding `MODEL_INI=RiskPaths.ini` command line argument to model make. Go to menu -> Terminal -> Configure Task -> build-RiskPaths and edit `tasks.json` at `"command": "make ....` line:
```js
{
    "tasks": [
        {
            "label": "build-RiskPaths",
            "command": "make MODEL_INI=RiskPaths.ini all publish run",
        // .... .... ....
        }]
}
```
That `MODEL_INI` argument will be passed to model executable when `make` run the model as:
```
ompp-linux/bin/RiskPathsD -ini RiskPaths.ini
```
