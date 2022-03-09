POST model workset upload request: server will prepare model workset data for upload.

This method only avaliable if server configured to create uploads for user.

*This is a beta version and may change in the future.*

Workset is a set of model input parameters (a.k.a. "scenario" input). Workset can be used to run the model.

As result of workset upload `oms` service does:
* upload archive, for example: `RiskPaths.set.New-Data.zip`
* extract workset `.csv` files with parameters into `RiskPaths.set.New-Data` folder
* extract workset `.json` metadata file
* create new or update existing New-Data workset in RiskPaths model database

Workset `.zip` archive does not have to conatin workset `.json` metadata file, it can include only `.csv` files with parameter values.
If workset `.zip` created by `dbcopy` utility or as result of UI download then it always contain workset `.json` metadata file, for example:
```
{
  "ModelName": "RiskPaths",
  "Name": "New-Data",
  "IsReadonly": false,
  "Txt": [{
      "LangCode": "EN",
      "Descr": "Model modified set of input parameters",
      "Note": ""
    }, {
      "LangCode": "FR",
      "Descr": "Modèle modifié ensemble de paramètres d'entrée",
      "Note": "Remarques sur l'ensemble d'entrées modifiées par le modèle"
    }
  ],
  "Param": [{
      "Name": "AgeBySex",
      "SubCount": 1,
      "Txt": [{
          "LangCode": "EN",
          "Note": "Age by Sex modified values"
        }
      ]
    }
  ]
}
```

**Method:**
```
POST /api/upload/model/:model/workset
POST /api/upload/model/:model/workset/:set
```

**Arguments:**
```
:model - (required) model digest or model name
```
Model can be identified by digest or by model name.
It is recommended to use digest because it is uniquely identifies model. It is possible to use model name,
which is more human readable than digest, but if there are multiple models with same name in database than result is undefined.
```
:set - (optional) workset name
```
Workset is uniquely identified by name (inside the model).
Different models can have worksets with same name, i.e. each model can have workset with name "Default".
This argument is and can ommited if workset `.zip` archive contain `.json` file with workset metadata, which must include name.

**Call examples:**
```
curl -v -X POST http://localhost:4040/api/upload/model/RiskPaths/workset/New-Data
curl -v -X POST http://localhost:4040/api/upload/model/c87bd08cc86da61332336384a491203b/workset/New-Data
```
