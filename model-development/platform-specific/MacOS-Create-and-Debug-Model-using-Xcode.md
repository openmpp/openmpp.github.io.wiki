### What do you need

* Download: [latest binary files and source code](https://github.com/openmpp/main/releases/latest)
* Documentation:
  * [MacOS Quick Start for Developers](MacOS-Quick-Start-Developer)
  * [MacOS: Create and Debug Models](MacOS-Create-and-Debug-Model)

### Prerequisites

* Tested on: latest MacOS, may work starting from Big Sur >= 11.1.
* Install Xcode and command line developer tools, if not installed already by Xcode: `xcode-select --install`.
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

