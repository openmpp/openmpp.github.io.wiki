GET state of model run job from queue.

This method allow get model run job request from the queue, results include:
* model run request options, for example: run name, number of sub-values (sub-samples);

*This is a beta version and may change in the future.*

**Method:**
```
GET /api/service/job/queue/:job
```

**Arguments:**
```
:job - (required) model run submission time stamp or job key
```
Job key consist of job submission timestamp and optional oms web-service instantance name concatenated by `-#-`.

**Call examples:**
```
http://localhost:4040/api/service/job/queue/2022_07_05_19_55_38_626
http://localhost:4040/api/service/job/queue/2022_07_05_19_55_38_626-%23-_4040
```

**Example:**
```
{
  "JobKey": "2022_07_05_19_55_38_626-#-_4040",
  "JobStatus": "",
  "SubmitStamp": "2022_07_05_19_55_38_626",
  "ModelName": "RiskPaths",
  "ModelDigest": "d90e1e9a49a06d972ecf1d50e684c62b",
  "RunStamp": "2022_07_05_19_55_38_627",
  "Opts": {
    "OpenM.MessageLanguage": "en-CA",
    "OpenM.RunName": "RiskPaths_Default_2022_07_05_19_55_37_495",
    "OpenM.SetName": "Default"
  },
  "Threads": 1,
  "Mpi": {
    "Np": 0
  },
  "Template": "",
  "Tables": [],
  "RunNotes": [],
  "LogFileName": "",
  "RunStatus": [],
  ],
  "Lines": []
}
```

**Example: empty response if model run job not found on server**
```
{
  "JobKey": "2022_07_08_22_36_46_123-#-_4040",
  "JobStatus": "",
  "SubmitStamp": "",
  "ModelName": "",
  "ModelDigest": "",
  "RunStamp": "",
  "Dir": "",
  "Opts": {},
  "Threads": 0,
  "Mpi": {
    "Np": 0
  },
  "Template": "",
  "Tables": [],
  "RunNotes": [],
  "LogFileName": "",
  "RunStatus": [],
  "Lines": []
}
```
