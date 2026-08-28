[Home](home) > **UI: Create new scenario or edit existing scenario**

[OpenM++ UI](Ompp-UI-User-Interface) > **Create new or edit existing scenario**

This topic shows functionality of the OpenM++ UI through annotated screenshots.
The UI can also be explored by hovering over elements to display short descriptions.

User can do:
* edit parameter values using UI:
  * enter parameter values by typing or selecting from classification
  * copy-paste parameter values as TSV (tab separated values)
  * download parameter values as CSV file
  * [upload parameter values as CSV file](Ompp-UI-Upload-Parameter-or-Scenario)
* create new scenario:
  * enter new scenario description and notes
  * copy parameter or group of parameters from previous model run into the new scenario
  * copy parameter or group of parameters from other scenario into the new scenario
  * remove parameter or group of parameters from scenario
  * create new scenario and copy parameters which are different from base model run
* delete scenario
* edit existing scenario:
  * edit scenario description and notes
  * copy parameter or group of parameters from previous model run into the scenario
  * copy parameter or group of parameters from other scenario
  * remove parameter or group of parameters from scenario
* [upload new scenario or upload new data to existing scenario](Ompp-UI-Upload-Parameter-or-Scenario)

It is recommended to use "partial" scenario to run the model.
Partial scenarios contain only parameters which you want to modify for your analysis.
For example, for `RiskPaths` model it can be only number of `Simulation Cases` and `Union Duration Baseline`.
All other parameters, which you don't want to change, can come either from previous model run, or from Default model scenario.


To create new scenario or to modify existing scenario click on Input Scenarios tab:

![OpenM++ UI: Create new scenario or edit existing scenario](./images/ompp_ui/omppUI_2_1_edit_scenario_2022_01_24.png "OpenM++ UI: Create new scenario or edit existing scenario")


To edit existing scenario or to modify parameter(s) do:
* select scenario from the list
* if scenario is "locked" then click on "unlock button"

**Imporatnt:**
After scenario editing completed click on "lock" button to use that scenario for model run.
Scenario must be "locked" in order to be runnable, you can NOT run "unlocked" scenario.

![OpenM++ UI: Select existing scenario to edit](./images/ompp_ui/omppUI_2_3_select_scenario_to_edit_parameter_2021_12_20.png "OpenM++ UI: Select existing scenario to edit")


In order to open parameter values editor click on parameter name in the scenario parameters tree.
For example, click on `UnionDurationBaseline` parameter of `RiskPaths` model.

*Please keep in mind, in openM++ number of Simulation Cases is also a model parameter (it is a different from Modgen).*

![OpenM++ UI: edit parameter](./images/ompp_ui/omppUI_2_4_edit_parameter_2021_11_01.png "OpenM++ UI: edit parameter")


To create new scenario click on new scenario button:

![OpenM++ UI: Create new scenario button](./images/ompp_ui/omppUI_2_2_create_new_scenario_button_2022_01_24.png "OpenM++ UI: Create new scenario button")


Create new scenario:
* provide new scenario name. It must be a valid file name, and cannot contain any of: ``` " ' ` : * ? > < | $ } { @ & ^ ; / \ ```
* you cannot change scenario name later, there is no "rename" scenario option;
* (optional) provide scenario description and notes, you always can change description and notes later.
* click on Save button to save scenario or on Cancel to discard your changes

![OpenM++ UI: Create new scenario](./images/ompp_ui/omppUI_2_7_create_new_scenario_form_2022_01_24.png "OpenM++ UI: Create new scenario")


After new scenario created you can add parameters into it by copy it:
* from previous model run
* or from other scenario

![OpenM++ UI: New empty scenario](./images/ompp_ui/omppUI_2_8_edit_scenario_empty_2022_01_24.png "OpenM++ UI: New empty scenario")


In order to copy parameter(s) from previous model run:
* click on "Copy from previous model run" button (see above)
* select parameter from model parameters tree
* click on plus button

![OpenM++ UI: Copy Simulation Cases parameter from previous model run](./images/ompp_ui/omppUI_3_02_edit_scenario_add_cases_2022_01_24.png "OpenM++ UI: Copy Simulation Cases parameter from previous model run")

![OpenM++ UI: Copy of Simulation Cases parameter completed](./images/ompp_ui/omppUI_3_03_edit_scenario_done_cases_2022_01_24.png "OpenM++ UI: Copy of Simulation Cases parameter completed")


After you are done with copy parameters from previous model click on Close button:

![OpenM++ UI: Close copy from previous model run panel](./images/ompp_ui/omppUI_3_04_edit_scenario_close_copy_run_2022_01_24.png "OpenM++ UI: Close copy from previous model run panel")


In order to copy parameter(s) from other input scenario:
* select source input scenario from the list. Source scenario must be "locked" otherwise you would not be able to select it as a source of parameters
* click on "Copy from other scenario" button (see below)

![OpenM++ UI: Select other scenario to copy parameters from it](./images/ompp_ui/omppUI_3_05_edit_scenario_select_copy_from_2022_01_24.png "OpenM++ UI: Select other scenario to copy parameters from it")

![OpenM++ UI: Close copy from previous model run panel](./images/ompp_ui/omppUI_3_06_edit_scenario_open_copy_from_2022_01_24.png "OpenM++ UI: Close copy from previous model run panel")


To copy parameter or group of parameters click on plus button in the scenario parameters tree

![OpenM++ UI: Copy group of parameters from other scenario](./images/ompp_ui/omppUI_3_07_edit_scenario_copy_group_2022_01_24.png "OpenM++ UI: Copy group of parameters from other scenario")


In order to delete parameter from your current scenario:
* click on minus button in the scenario parameters tree:
* confirm "Yes" to remove parameter values from scenario.

![OpenM++ UI: Delete parameter from scenario](./images/ompp_ui/omppUI_3_08_edit_scenario_remove_2022_01_24.png "OpenM++ UI: Delete parameter from scenario")

![OpenM++ UI: Confirm parameter delete from scenario](./images/ompp_ui/omppUI_3_09_edit_scenario_confirm_remove_2022_01_24.png "OpenM++ UI: Confirm parameter delete from scenario")


After you are done with copy parameters from other scenario click on Close button:

![OpenM++ UI: Close copy from other scenario panel](./images/ompp_ui/omppUI_3_10_edit_scenario_close_copy_from_2022_01_24.png "OpenM++ UI: Close copy from other scenario panel")


User can create new scenario from results of run comparison.
In that case scenario will include all parameters of that model run which are different from the base model run.

![OpenM++ UI: Create new scenario from run comparison](./images/ompp_ui/omppUI_scenario_from_run_compare_1_2022_03_10.png "OpenM++ UI: Create new scenario from run comparison")
