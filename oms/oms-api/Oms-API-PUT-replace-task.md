Create new or replace existing modeling task definition: including task text (description and notes) and list of task input sets (worksets).

It does delete existing and insert new rows into task_txt and task_set db tables.
If task does not exist then new task created by inserting into task_lst table.

Following parts can be submitted as JSON body (see example below):
* model name
* model digest
* task name
* task text as array of: language code, description, notes
* task input worksets as array of workset names

Model can be identified by digest or by model name. It is recommended to use digest because it is uniquely identifies model.
It is possible to use model name, which is more human readable than digest, but if there are multiple models with same name in database than result is undefined.

Task is uniquely identified by name (inside the model).
Different models can have tasks with same name, i.e. each model can have task with name "My First Task".

If task name not specified or empty then new task created with unique name.

Task input worksets must already exist in database: all workset names must exist in workset_lst table.

*This is a beta version and may change in the future.*

**Method:**
```
PUT  /api/task-new
```
For example:
```
curl -v -X PUT  -H "Content-Type: application/json" http://localhost:4040/api/task-new -d @test.json
```

**JSON argument:**

It is expected to be similar JSON return of [GET task including text in all languages](Oms-API-GET-task-text-all) method.
It can include only following parts of GET results:
* Task.ModelName
* Task.ModelDigest
* Task.Name
* Task.Txt
* Task.Set

For example (test.json file):

```
{
  "ModelName": "modelOne",
  "ModelDigest": "_201208171604590148_",
  "Name": "task-2",
  "Txt": [{
      "LangCode": "EN",
      "Descr": "Task Two for Model One",
      "Note": "Task Two: two set of input parameters"
    }, {
      "LangCode": "FR",
      "Descr": "(FR) Task Two for Model One",
      "Note": ""
    }
  ],
  "Set": [
    "modelOne_other"
  ]
}
```

**JSON response:**

```
{
  "Name":"auto_name_task_2020_05_01_15_25_38_208"
}
```

