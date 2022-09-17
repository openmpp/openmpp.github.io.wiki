[Home](home) > **Run the Model**

This topic shows functionality of the OpenM++ UI through annotated screenshots.
The UI can also be explored by hovering over elements to display short descriptions.

It is recommended to use "partial" scenario to run the model.
Partial scenarios contain only parameters which you want to modify for your analysis.
For example, for `RiskPaths` model it can be only number of `Simulation Cases` and `Union Duration Baseline`.
All other parameters, which you don't want to change, can come from previous model run (a.k.a. Base Run).

**Sub-values: sub-samples, members, replicas:**
*Following terms: "simulation member", "replicate", "sub-sample" are often used in micro-simulation conversations interchangeably, depending on context.
To avoid terminology discussion openM++ uses "sub-value" as equivalent of all above and it is the same as "sub-sample" in Modgen.*

In order to run the the model please click on **Run the Model** tab or select it from the menu and do:

* enter model run name, it must be a valid file name, and cannot contain any of: ``` " ' ` : * ? > < | $ } { @ & ^ ; / \ ```
* you cannot change run name later, there is no "rename" model run option;
* enter number of sub-values (sub-samples) for your model run;
* **make sure** you have your input scenario check box selected;
* typically your scenario does not contain all model parameters, **make sure** proper base run is selected;
* enter run description and (optional) run notes, you can always edit it later;
* select output tables which you want to retain in your model run results.

Other (advanced) model run options can be pre-selected by clicking on suitable option button.
For example, if you have back-end computational cluster then you may see "Large Run" button, clicking on it sets advanced Cluster Run Options.

![OpenM++ UI: run the model](./images/ompp_ui/omppUI_4_1_run_model_2022_02_01.png "OpenM++ UI: run the model")

#### Model run output tables selection:

![OpenM++ UI: model run output tables selection](./images/ompp_ui/omppUI_4_2_run_output_tables_2022_02_01.png "OpenM++ UI: model run output tables selection")

#### Example of advanced options to run the model on back-end computational cluster:

![OpenM++ UI: Large model run on cluster](./images/ompp_ui/omppUI_4_3_run_on_cluster_2022_02_01.png "OpenM++ UI: Large model run on cluster")

#### Model run jobs: queue and status:

If model run jobs and service status enabled on your local workstation or in cloud then from  Service Status page you can:
* your own current model runs queue and als total of CPU cores required to run jobs from all users
* rearrange your model run queue
* delete your model run job from the queue
* see the history of model runs
* re-submit model run again if it was failed
* see currently active model runs
* cancel (stop) modl run
* see all servers status and load

![OpenM++ UI: Model run jobs: queue and status](./images/ompp_ui/omppUI_jobs_2022_09_06.png "OpenM++ UI: Model run jobs: queue and status")

