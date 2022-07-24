GET web-service state.

This method return web-service state, including model run state.

*This is a beta version and may change in the future.*

**Method:**
```
GET /api/service/state
```

**Call examples:**
```
http://localhost:4040/api/service/state
```

**Example:**
```
{
  "IsJobControl": true,
  "UpdateDateTime": "2022-07-05 22:12:31.408",
  "IsPaused": false,
  "Queue": [],
  "Active": [
    {
      "JobKey": "2022_07_01_20_54_38_244-#-_4040",
      "SubmitStamp": "2022_07_01_20_54_38_244",
      "Pid": 0,
      "CmdPath": "",
      "ModelName": "OncoSimX-allcancers",
      "ModelDigest": "30ae376378c9c59913c7f81fdf9182d6",
      "RunStamp": "2022_07_01_20_54_38_245",
      "Dir": "",
      "Opts": {
        "OpenM.BaseRunDigest": "356a69ced4a89b768ff3f36d2f2b5617",
        "OpenM.MessageLanguage": "en-CA",
        "OpenM.RunName": "OncoSimX-allcancers 6000 cases",
        "OpenM.SetName": "New_6000",
        "OpenM.SubValues": "12"
      },
      "Env": null,
      "Threads": 3,
      "Mpi": {
        "Np": 0
      },
      "Template": "",
      "Tables": [],
      "RunNotes": [],
      "LogFileName": "OncoSimX-allcancers.2022_07_01_20_54_38_245.console.log"
    }
  ],
  "History": [
    {
      "JobKey": "2022_06_30_23_25_59_448-#-_4040",
      "SubmitStamp": "2022_06_30_23_25_59_448",
      "ModelName": "OncoSimX-allcancers",
      "ModelDigest": "30ae376378c9c59913c7f81fdf9182d6",
      "RunStamp": "2022_06_30_23_25_59_458",
      "JobStatus": "success"
    }
  ]
}
```
