GET web-service configuration.

This method return web-service configuration and environment variables which names started from `OM_CFG_` prefix.

*This is a beta version and may change in the future.*

**Method:**
```
GET /api/service/config
```

Call examples:
```
http://localhost:4040/api/service/config
```

**Example:**
```
{
  "RootDir": "",
  "RowPageMaxSize": 100,
  "RunHistoryMaxSize": 100,
  "DoubleFmt": "%.15g",
  "LoginUrl": "",
  "LogoutUrl": "",
  "Env": {
    "OM_CFG_LOGIN_URL": "/login_required.html",
    "OM_CFG_LOGOUT_URL": "/login?logout=true"
  },
  "ModelCatalog": {
    "ModelDir": "models/bin",
    "ModelLogDir": "models/log",
    "IsLogDirEnabled": true,
    "LastTimeStamp": ""
  },
  "RunCatalog": {
    "RunTemplates": [
      "run.Win32.Debug.template.txt",
      "run.x64.Debug.template.txt",
      "run.x64.Release.template.txt"
    ],
    "DefaultMpiTemplate": "mpi.ModelRun.template.txt",
    "MpiTemplates": [
      "mpi.ModelRun.template.txt"
    ]
  }
}
```

