GET web-service configuration.

This method return web-service configuration and environment variables which names started from `OM_CFG_` prefix.

*This is a beta version and may change in the future.*

**Method:**
```
GET /api/service/config
```

**Call examples:**
```
http://localhost:4040/api/service/config
```

**Example:**
```
{
  "OmsName": "_4040",
  "RowPageMaxSize": 100,
  "RunHistoryMaxSize": 100,
  "DoubleFmt": "%.15g",
  "LoginUrl": "",
  "LogoutUrl": "",
  "AllowUserHome": true,
  "AllowDownload": true,
  "AllowUpload": true,
  "IsJobControl": true,
  "Env": {
    "OM_CFG_INI_ALLOW": "true",
    "OM_CFG_INI_ANY_KEY": "true"
  },
  "ModelCatalog": {
    "ModelDir": "models/bin",
    "ModelLogDir": "models/log",
    "IsLogDirEnabled": true,
    "LastTimeStamp": "2020_07_15_17_11_27_969"
  },
  "RunCatalog": {
    "RunTemplates": [
      "run.Debug.template.txt"
    ],
    "DefaultMpiTemplate": "mpi.ModelRun.template.txt",
    "MpiTemplates": [
      "mpi.ModelRun.template.txt"
    ],
    "Presets": [
      {
        "Name": "any_model.1.Use_Defaults",
        "Options": "{\n  \"Text\": [{\n      \"LangCode\": \"EN\",\n      \"ShortLabel\": \"Default Options\",\n      \"Descr\": \"Use default model run options\"\n    }, {\n      \"LangCode\": \"FR\",\n      \"ShortLabel\": \"Options par défaut\",\n      \"Descr\": \"Utiliser les options d'exécution du modèle par défaut\"\n    }\n  ],\n  \"threadCount\": 1,\n  \"workDir\": \"\",\n  \"csvDir\": \"\",\n  \"csvCodeId\": \"enumCode\",\n  \"useIni\": false,\n  \"iniAnyKey\": false,\n  \"profile\": \"\",\n  \"sparseOutput\": false,\n  \"progressPercent\": 1,\n  \"progressStep\": 0.0,\n  \"runTmpl\": \"\",\n  \"mpiNpCount\": 0,\n  \"mpiOnRoot\": false,\n  \"mpiTmpl\": \"\"\n}\n"
      },
      {
        "Name": "any_model.2.Large_Run",
        "Options": "{\n  \"Text\": [{\n      \"LangCode\": \"EN\",\n      \"ShortLabel\": \"Large Run\",\n      \"Descr\": \"Large model run: use back-end MPI Cluster\"\n    }, {\n      \"LangCode\": \"FR\",\n      \"ShortLabel\": \"Grande Course\",\n      \"Descr\": \"Grande exécution de modèle : utilisez le cluster MPI back-end\"\n    }\n  ],\n  \"threadCount\": 3,\n  \"mpiNpCount\": 5,\n  \"mpiOnRoot\": false,\n  \"mpiTmpl\": \"mpi.c-all4.template.txt\"\n}\n"
      }
    ]
  }
}
```

