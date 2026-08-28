[Home](home) > **UI: Upload input scenario or parameters**

[OpenM++ UI](Ompp-UI-User-Interface) > **Upload input scenario or parameters**

This topic shows functionality of the OpenM++ UI through annotated screenshots.
The UI can also be explored by hovering over elements to display short descriptions.

User can modify existing or create new input scenario by uploading `scenario.zip` archive.
Such archive can be created by `dbcopy` utility or through UI download or by [Create Import Set utility](create-import-set).
In most simplest case such ZIP archive can contain one or more CSV parameter file(s).

User also can replace existing parameter values by uploading parameter CSV file.

To edit existing scenario or to modify parameter(s) do:
* select scenario from the list
* if scenario is "locked" then click on "unlock button"

**Imporatnt:**
After scenario editing completed click on "lock" button to use that scenario for model run.
Scenario must be "locked" in order to be runnable, you can NOT run "unlocked" scenario.

![OpenM++ UI: Select existing scenario to edit](./images/ompp_ui/omppUI_2_3_select_scenario_to_edit_parameter_2021_12_20.png "OpenM++ UI: Select existing scenario to edit")

To replace existing parameter values by uploading parameter CSV file click on Upload parameter button:

![OpenM++ UI: Click to upload parameter CSV file](./images/ompp_ui/omppUI_upload_parameter_csv_1_start_2022_03_08.png "OpenM++ UI: Click to upload parameter CSV file")

Parameter.csv files described at:
* [How To Set Model Parameters](Model-Data-Get-and-Set-Quick-Start#parameters-csv-files)
* [Model Run: How model finds input parameters](Model-Run-and-Parameters#how-model-finds-input-parameters-csv-file)

It is possible to supply multiple sub-values inside of parameter.csv file, in that case:
* user must specify number of sub-values in the input CSV file
* user can specify default sub-value ID for that parameter, if it is not a zero.

![OpenM++ UI: upload parameter](./images/ompp_ui/omppUI_upload_parameter_csv_2_do_2022_03_08.png "OpenM++ UI: upload parameter")

**User can upload scenario ZIP archive from input scenarios list page:**

![OpenM++ UI: click to upload scenario](./images/ompp_ui/omppUI_upload_scenario_1_start_2022_03_08.png "OpenM++ UI: click to upload scenario")

![OpenM++ UI: do upload scenario](./images/ompp_ui/omppUI_upload_scenario_2_do_2022_03_08.png "OpenM++ UI: do upload scenario")

It is also possible to do upload from Downloads and Uploads page:

![OpenM++ UI: select scenario .zip to upload](./images/ompp_ui/omppUI_upload_scenario_page_1_do_2022_03_08.png "OpenM++ UI: select scenario .zip to upload")

![OpenM++ UI: upload scenario completed](./images/ompp_ui/omppUI_upload_scenario_page_2_done_2022_03_08.png "OpenM++ UI: upload scenario completed")
