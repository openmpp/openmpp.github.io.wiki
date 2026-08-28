[Home](home) > **OpenM++ User Interface**

This topic shows functionality of the OpenM++ UI through annotated screenshots.  The UI can also be explored by hovering over elements to display short descriptions.

#### Related topics
* [Starting the UI](Ompp-UI-Start_User-Interface) How to start the UI
* [Create new or edit existing scenario](Ompp-UI-Create-New-or-Edit-Scenario)
* [Upload input scenario or parameters](Ompp-UI-Upload-Parameter-or-Scenario)
* [Run the Model](Ompp-UI-Run-the-Model)
* [Use ini-files or CSV parameter files](Ompp-UI-Use-Model-Ini-or-Csv-Files)
* [Compare model run results](Ompp-UI-Run-Compare)
* [Aggregate and Compare Microdata](Ompp-UI-Microdata-Aggregate-and-Compare)
* [Filter run results by value](Ompp-UI-Filter-by-value)
* [Disk space usage and cleanup](Ompp-UI-Disk-Space-Cleanup)
* [Copy Model from the Library](Ompp-UI-Copy-Model)
* [Cloud administrator UI](Ompp-UI-cloud-admin)

#### Topic contents
* [Introduction and Background](#introduction-and-background)
* [Terminology and Concepts](#terminology-and-concepts)
* [Screenshots: Chart](#screenshots-chart)
* [Screenshot: Heat map](#screenshot-heat-map)
* [Screenshot: Ad hoc measures](#screenshot-ad-hoc-measures)
* [Screenshot: Model runs](#screenshot-model-runs)
* [Screenshot: create new scenario or edit existing scenario](#screenshot-create-new-scenario-or-edit-existing-scenario)
* [Screenshot: Create new scenario](#screenshot-create-new-scenario)
* [Screenshot: Select existing scenario to edit](#screenshot-select-existing-scenario-to-edit)
* [Screenshot: Edit parameter](#screenshot-edit-parameter)
* [Screenshot: Run the model](#screenshot-run-the-model)
* [Screenshot: Compare model runs](#screenshot-compare-model-runs)
* [Screenshot: Compare run parameters](#screenshot-compare-run-parameters)
* [Screenshot: Download model data](#screenshot-download-model-data)
* [Screenshot: Upload scenario](#screenshot-upload-scenario)
* [Screenshot: Download parameter](#screenshot-download-parameter)
* [Screenshot: Upload parameter](#screenshot-upload-parameter)
* [Screenshot: Session state and settings](#screenshot-session-state-and-settings)

### Introduction and Background

The Open++ user interface is a lightweight web UI which can be run from any browser.  It is
* scalable: can be run on single end-user desktop and in cluster environment
* cloud ready: can be deployed in private or public cloud (Amazon AWS, Microsoft Azure, Google Cloud, etc.)
* portable: works on Windows, Linux and MacOS, 32 and 64 bit versions
* open source

The OpenM++ UI is an advanced beta which includes significant portions of core functionality but omits others.
The underlying software architecture is modern and layered, to make it easy to change or evolve the UI.

Your feedback on the openM++ UI is welcomed. Please feel free to join and participate in [discussion of the openM++ UI on GitHub](https://github.com/openmpp/UI/discussions).

[[back to topic contents]](#topic-contents)

### Terminology and Concepts

Some key terms:

Term              | Meaning
------------------|---------
Scenario          | A set of one or more parameters and the values of those parameters.
Partial scenario  | A scenario which does not include all parameters.
Complete scenario | A scenario consisting of *all* parameters.
Run specification | A completely specified set of parameters.  It can be either A) a complete scenario or B) a partial scenario combined with a base run or a complete scenario.
Completed run     | All input parameters together with output tables resulting from a model execution.

When a model is first built and published, it includes a complete scenario which is normally named Default. It does not necessarily include a run.

A scenario is best thought of as a *subset* of parameters and their values.  Those values are typically modified with respect to some other scenario or run.

A partial scenario cannot be run.  It must first be paired with a base run or a complete scenario to supply values for parameters which are absent from the partial scenario.  That pairing results in a run specification.

A scenario does not become a run when a run specification uses it or when a run is submitted.  Scenarios are independent of runs. For example, the same scenario could be combined with two different base runs to produce two new runs, each with its own run name.

A scenario has a name given when it was created.

A run has a name given when it was specified.

Depending on the names a user chooses, a scenario might have the same name as a run, but it is nevertheless a different kind of object.

[[back to topic contents]](#topic-contents)

### Screenshots: Chart

![OpenM++ UI: columns chart](./images/ompp_ui/omppUI_chart_1_column_2025-05-12.png "OpenM++ UI: Columns chart")
![OpenM++ UI: spline chart](./images/ompp_ui/omppUI_chart_2_spline_2025-06-01.png "OpenM++ UI: Cubic Spline chart")
![OpenM++ UI: donut chart](./images/ompp_ui/omppUI_chart_3_donut_2025-06-01.png "OpenM++ UI: Donut chart")
![OpenM++ UI: rows chart](./images/ompp_ui/omppUI_chart_4_row_2025-06-01.png "OpenM++ UI: Rows chart")
[[back to topic contents]](#topic-contents)

### Screenshot: Heat map

![OpenM++ UI: heat map](./images/ompp_ui/omppUI_heatmap_cv_3_2025_03_29.png "OpenM++ UI: heat map")
[[back to topic contents]](#topic-contents)

### Screenshot: Ad hoc measures

![OpenM++ UI: ad hoc measures](./images/ompp_ui/omppUI_ad_hoc_values_2023_11_03.png "OpenM++ UI: ad hoc measures")
[[back to topic contents]](#topic-contents)

### Screenshot: Model runs

![OpenM++ UI: model runs](./images/ompp_ui/omppUI_1_model_runs_2021_08_04.png "OpenM++ UI: model runs")
[[back to topic contents]](#topic-contents)

### Screenshot: Create new scenario or edit existing scenario

![OpenM++ UI: Create new scenario or edit existing scenario](./images/ompp_ui/omppUI_2_1_edit_scenario_2022_01_24.png "OpenM++ UI: Create new scenario or edit existing scenario")
[[back to topic contents]](#topic-contents)

### Screenshot: Create new scenario

![OpenM++ UI: Create new scenario](./images/ompp_ui/omppUI_2_2_create_new_scenario_button_2022_01_24.png "OpenM++ UI: Create new scenario")
[[back to topic contents]](#topic-contents)

### Screenshot: Select existing scenario to edit

![OpenM++ UI: Select existing scenario to edit](./images/ompp_ui/omppUI_2_3_select_scenario_to_edit_parameter_2021_12_20.png "OpenM++ UI: Select existing scenario to edit")
[[back to topic contents]](#topic-contents)

### Screenshot: Edit parameter

![OpenM++ UI: edit parameter](./images/ompp_ui/omppUI_2_4_edit_parameter_2021_11_01.png "OpenM++ UI: edit parameter")
[[back to topic contents]](#topic-contents)

### Screenshot: Run the model

![OpenM++ UI: run the model](./images/ompp_ui/omppUI_4_1_run_model_2022_02_01.png "OpenM++ UI: run the model")
[[back to topic contents]](#topic-contents)

### Screenshot: Compare model runs

![OpenM++ UI: compare model runs](./images/ompp_ui/omppUI_4_4_run_compare_select_2021-11-30.png "OpenM++ UI: compare model runs")
[[back to topic contents]](#topic-contents)

### Screenshot: Compare run parameters

![OpenM++ UI: compare run parameters](./images/ompp_ui/omppUI_4_5_run_compare_parameters_2021-11-30.png "OpenM++ UI: compare run parameters")
[[back to topic contents]](#topic-contents)

### Screenshot: Download model data

![OpenM++ UI: download model data](./images/ompp_ui/omppUI_5_1_download_page_2021_08_04.png "OpenM++ UI: download model data")
[[back to topic contents]](#topic-contents)

### Screenshot: Upload scenario

![OpenM++ UI: upload scenario](./images/ompp_ui/omppUI_upload_scenario_page_1_do_2022_03_08.png "OpenM++ UI: upload scenario")
[[back to topic contents]](#topic-contents)

### Screenshot: Download parameter

![OpenM++ UI: download parameter](./images/ompp_ui/omppUI_5_2_download_parameter_to_csv_2021-11-30.png "OpenM++ UI: download parameter")
[[back to topic contents]](#topic-contents)

### Screenshot: Upload parameter

![OpenM++ UI: upload parameter](./images/ompp_ui/omppUI_upload_parameter_csv_2_do_2022_03_08.png "OpenM++ UI: upload parameter")
[[back to topic contents]](#topic-contents)

### Screenshot: Session state and settings

![OpenM++ UI: Session state and settings](./images/ompp_ui/omppUI_settings_2022_01_12.png "OpenM++ UI: download parameter")
[[back to topic contents]](#topic-contents)
