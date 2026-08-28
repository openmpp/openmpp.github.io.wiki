[Home](home) > **UI: Compare model run results**

[OpenM++ UI](Ompp-UI-User-Interface) > **Compare model run results**

This topic shows functionality of the OpenM++ UI through annotated screenshots.
The UI can also be explored by hovering over elements to display short descriptions.
If you want to compare model runs microdata please see: [Aggregate and Compare Microdata](Ompp-UI-Microdata-Aggregate-and-Compare)

User can select multiple runs to compare results:
* select Base run first
* select one or more runs to compare (Variant runs)

![OpenM++ UI: select model runs to compare](./images/ompp_ui/omppUI_run_compare_1_select_runs_2023_11_03.png "OpenM++ UI: select model runs to compare")

Click on the Base run Info icon to view runs comparison summary:
* list of runs to Compare
* list of different parameters
* list of different output tables
* list of missing (suppressed tables)
* list of different microdata entities
* list of missing microdata entities

![OpenM++ UI: model runs comparison summary](./images/ompp_ui/omppUI_run_compare_1_summary_2023_11_03.png "OpenM++ UI: model runs comparison summary")

### Compare output tables

**Imporatnt:** It is strongly recommended to drag Measure dimension on columns or rows:

![OpenM++ UI: drag measure dimension on rows or columns](./images/ompp_ui/omppUI_run_compare_2_drag_measure_2023_11_03.png "OpenM++ UI: drag measure dimension on rows or columns")

Select how you want to compare run values:
* calculate values difference: `Variant - Base`
* calculate values ratio: `Variant / Base`
* calculate percentage of difference: `100* (Variant - Base) / Base`

![OpenM++ UI: select comparison method](./images/ompp_ui/omppUI_run_compare_3_select_2023_11_03.png "OpenM++ UI: select comparison method")

See the relust:
* run values side by side
* calculated comparison values

![OpenM++ UI: see comparison result](./images/ompp_ui/omppUI_run_compare_4_values_2023_11_03.png "OpenM++ UI: see comparison result")

It is also possible to:
* show only comparison calculated values, for example only percentage and hide source run values
* show only model run values side by side

![OpenM++ UI: see only calculated comparison](./images/ompp_ui/omppUI_run_compare_5_only_cmp_values_2023_11_03.png "OpenM++ UI: see only calculated comparison")

![OpenM++ UI: see only run values side by side](./images/ompp_ui/omppUI_run_compare_6_only_run_values_2023_11_03.png "OpenM++ UI: see only run values side by side")

