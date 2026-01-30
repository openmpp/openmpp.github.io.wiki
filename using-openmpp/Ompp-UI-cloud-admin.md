[Home](home) > **Cloud administrator UI**

This topic shows functionality of the OpenM++ UI through annotated screenshots.
The UI can also be explored by hovering over elements to display short descriptions.

There is a special UI which allows IT administartors view shared resources status, users activity and model runs.
It is only possible if openM++ configured to run on shared resources.
For example in cloud where there is a front-end server(s), shared storage and back-end computational cluster of servers to run the models.
In that case some instance(s) of `oms` web-service can be granted "global admin" privileges, e.g.:
```
oms -l localhost:4040 -oms.Name admin_4040 -oms.JobDir job -oms.AdminAll
```
Use of `-oms.AdminAll` option would allow IT admin to see:
- status of back-end computational servers
- resources usage (storage space, CPU cores, memory)
- active model runs
- model runs queue
- model runshistory from shadow `job/past/` directory
- pause or resume all model runs queues
- delete model run request from any users queue
- view model run job state: content of JSON files from `job/active`, `job/queue`, `job/past/yyyy_mm` directorires
- view model run logs

To open "global admin" UI select "Admin Status" in main UI menu.

![OpenM++ UI: Cloud administrator UI](./images/ompp_ui/omppUI_admin_all_2026_01_28.png "OpenM++ UI: Cloud administrator UI")
