Get status of modeling task run.

**Methods:**
```
GET /api/model/:model/task/:task/run-status/run/:run
GET /api/task-run-status?model=modelNameOrDigest&task=taskName&run=taskRunStampOrName
```

**Arguments:**
```
:model - (required) model digest or model name
```
Model can be identified by digest or by model name. It is recommended to use digest because it is uniquely identifies model. It is possible to use model name, which is more human readable than digest, but if there are multiple models with same name in database than result is undefined.
```
:task - (required) modeling task name
```
Task is uniquely identified by name (inside the model). Different models can have tasks with same name, i.e. each model can have task with name "My First Task".
```
:run - (required) modeling task run stamp or task run name
```
Task run stamp and task run name can be explicitly specified as model run options.
If task run stamp not specified then it automatically generated as timestamp string, ex.: 2016_08_17_21_07_55_123.
It is recommended to specify unique run stamp or run name when you are running the modeling task.
If task run stamp or task run name is not unique then result of this call is undefined.
You can use [GET status of modeling task run list](Oms-API-GET-task-run-status-list) method to get status of multiple runs with same name or stamp.

**Call examples from browser:**
```
http://localhost:4040/api/model/modelOne/task/taskOne/run-status/run/First%20Task%20Run
http://localhost:4040/api/model/_201208171604590148_/task/taskOne/run-status/run/2019_01_17_19_59_53_260
http://localhost:4040/api/task-run-status?model=modelOne&task=taskOne&run=First+Task+Run
```

**Return example:**
*This is a beta version and may change in the future.*
```
{
  "TaskRunId": 101,
  "TaskId": 1,
  "Name": "First Task Run",
  "SubCount": 1,
  "CreateDateTime": "2019-01-17 19:59:53.260",
  "Status": "s",
  "UpdateDateTime": "2019-01-17 19:59:53.539",
  "RunStamp": "2019_01_17_19_59_53_260"
}
```

