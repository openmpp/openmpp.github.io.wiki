GET archive state.

This method return current state of archiving job, result is identical to the content of `archive-state.json` file located in server archive directory.

Archiving job is an automatic cleanup of user data and it does:
* move old model runs from database into archive directory text files and .zip archives
* move old input scenarios from database into archive directory text files and .zip archives
* delete old files from user download directory
* delete old files from user upload directory
* delete old files from user archive directory
In above "old" means older than `-oms.ArchiveDays` option value.

Archiving enabled at `oms.exe` startup by providing positive number of "archive days" option, for example:
```
oms.exe -oms.ArchiveDir archive -oms.ArchiveDays 62
```

*This is a beta version and may change in the future.*

**Method:**
```
GET /api/archive/state
```

**Call examples:**
```
http://localhost:4040/api/archive/state
```

**Example:**
```
{
  "IsArchive": true,
  "ArchiveDays": 3,
  "AlertDays": 2,
  "ArchiveDateTime": "2023-04-16 21:55:41.253",
  "AlertDateTime": "2023-04-17 21:55:41.253",
  "UpdateDateTime": "2023-04-19 21:55:41.253",
  "Model": [
    {
      "ModelDigest": "6ea6d7fe44b76493c5d13ae6d01bdd35",
      "ModelName": "RiskPaths",
      "Version": "3.0.0.0",
      "Run": [
        {
          "ModelName": "RiskPaths",
          "ModelDigest": "6ea6d7fe44b76493c5d13ae6d01bdd35",
          "ModelVersion": "3.0.0.0",
          "ModelCreateDateTime": "2023-02-01 01:37:28.697",
          "Name": "Microdata to CSV",
          "SubCount": 1,
          "SubStarted": 1,
          "SubCompleted": 1,
          "CreateDateTime": "2023-02-01 01:37:54.114",
          "Status": "s",
          "UpdateDateTime": "2023-02-01 01:37:54.910",
          "RunDigest": "ecfbf3f5268dfcf7e346ac7586e8bfff",
          "ValueDigest": "0f454b3af0d30f9f0614a9ce23e5cbfd",
          "RunStamp": "2023_02_01_01_37_54_077",
          "Txt": [],
          "Opts": {},
          "Param": [],
          "Table": [],
          "Entity": [],
          "Progress": []
        },
        {
          "ModelName": "RiskPaths",
          "ModelDigest": "6ea6d7fe44b76493c5d13ae6d01bdd35",
          "ModelVersion": "3.0.0.0",
          "ModelCreateDateTime": "2023-02-01 01:37:28.697",
          "Name": "Microdata to database",
          "SubCount": 1,
          "SubStarted": 1,
          "SubCompleted": 1,
          "CreateDateTime": "2023-02-01 01:37:54.962",
          "Status": "s",
          "UpdateDateTime": "2023-02-01 01:37:55.792",
          "RunDigest": "9317b0f9e8eecca559298c968a634692",
          "ValueDigest": "0f454b3af0d30f9f0614a9ce23e5cbfd",
          "RunStamp": "2023_02_01_01_37_54_931",
          "Txt": [],
          "Opts": {},
          "Param": [],
          "Table": [],
          "Entity": [],
          "Progress": []
        },
        {
          "ModelName": "RiskPaths",
          "ModelDigest": "6ea6d7fe44b76493c5d13ae6d01bdd35",
          "ModelVersion": "3.0.0.0",
          "ModelCreateDateTime": "2023-02-01 01:37:28.697",
          "Name": "Microdata to database, last NULL",
          "SubCount": 1,
          "SubStarted": 1,
          "SubCompleted": 1,
          "CreateDateTime": "2023-02-01 01:37:55.855",
          "Status": "s",
          "UpdateDateTime": "2023-02-01 01:37:56.682",
          "RunDigest": "d142c89878187dbbb165e6085c5076d7",
          "ValueDigest": "0f454b3af0d30f9f0614a9ce23e5cbfd",
          "RunStamp": "2023_02_01_01_37_55_813",
          "Txt": [],
          "Opts": {},
          "Param": [],
          "Table": [],
          "Entity": [],
          "Progress": []
        },
        {
          "ModelName": "RiskPaths",
          "ModelDigest": "6ea6d7fe44b76493c5d13ae6d01bdd35",
          "ModelVersion": "3.0.0.0",
          "ModelCreateDateTime": "2023-02-01 01:37:28.697",
          "Name": "RiskPaths_New cases less_2023_03_07_18_33_51_968",
          "SubCount": 1,
          "SubStarted": 1,
          "SubCompleted": 1,
          "CreateDateTime": "2023-03-07 18:33:55.883",
          "Status": "s",
          "UpdateDateTime": "2023-03-07 18:35:04.971",
          "RunDigest": "114bd079adc08c96f86f22333cf33ef7",
          "ValueDigest": "0d2ce805672b638391ad24a5b31a63bd",
          "RunStamp": "2023_03_07_18_33_55_848",
          "Txt": [],
          "Opts": {},
          "Param": [],
          "Table": [],
          "Entity": [],
          "Progress": []
        },
        {
          "ModelName": "RiskPaths",
          "ModelDigest": "6ea6d7fe44b76493c5d13ae6d01bdd35",
          "ModelVersion": "3.0.0.0",
          "ModelCreateDateTime": "2023-02-01 01:37:28.697",
          "Name": "RiskPaths_2023_04_16_17_54_41_832",
          "SubCount": 1,
          "SubStarted": 1,
          "SubCompleted": 1,
          "CreateDateTime": "2023-04-16 17:54:43.647",
          "Status": "s",
          "UpdateDateTime": "2023-04-16 17:55:57.212",
          "RunDigest": "5347d0cb2d7a2ef93c058fe26369f886",
          "ValueDigest": "0d2ce805672b638391ad24a5b31a63bd",
          "RunStamp": "2023_04_16_17_54_43_565",
          "Txt": [],
          "Opts": {},
          "Param": [],
          "Table": [],
          "Entity": [],
          "Progress": []
        }
      ],
      "Set": [
        {
          "ModelName": "RiskPaths",
          "ModelDigest": "6ea6d7fe44b76493c5d13ae6d01bdd35",
          "ModelVersion": "3.0.0.0",
          "ModelCreateDateTime": "2023-02-01 01:37:28.697",
          "Name": "New cases",
          "BaseRunDigest": "",
          "IsReadonly": true,
          "UpdateDateTime": "2023-04-03 12:20:37.450",
          "IsCleanBaseRun": false,
          "Txt": [],
          "Param": []
        },
        {
          "ModelName": "RiskPaths",
          "ModelDigest": "6ea6d7fe44b76493c5d13ae6d01bdd35",
          "ModelVersion": "3.0.0.0",
          "ModelCreateDateTime": "2023-02-01 01:37:28.697",
          "Name": "New cases less",
          "BaseRunDigest": "",
          "IsReadonly": true,
          "UpdateDateTime": "2023-04-03 12:21:25.412",
          "IsCleanBaseRun": false,
          "Txt": [],
          "Param": []
        }
      ],
      "RunAlert": [],
      "SetAlert": []
    }
  ]
}
```
