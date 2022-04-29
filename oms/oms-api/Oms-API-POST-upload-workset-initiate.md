POST model workset upload request: upload workset zip file on server and start copy it into database.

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
  "ModelDigest":"d90e1e9a49a06d972ecf1d50e684c62b",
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
POST /api/upload/model/:model/no-digest-check/workset
POST /api/upload/model/:model/no-digest-check/workset/:set
```

Methods with `/no-digest-check/` do call `dbcopy` with `-dbcopy.NoDigetCheck` option.
You can use it to upload workset from different version of the model.
By default `dcopy` do compare `ModelDigest` from `json` metadata and does not allow to import workset if destination model digest is different.
If you are using `/no-digest-check/` then `dbcopy` ignore digest and rely on model name only. 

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
curl -v -X POST -F "filename=@modelOne.set.New.zip" http://localhost:4040/api/upload/model/modelOne/workset/New
curl -v -X POST -F "filename=@modelOne.set.Any.zip" http://localhost:4040/api/upload/model/modelOne/workset
curl -v -X POST -F "@modelOne.set.5% rate.zip" http://localhost:4040/api/upload/model/modelOne/no-digest-check/workset
```
