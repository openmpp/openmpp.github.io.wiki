Get model languages.

**Methods:**
```
GET /api/model/:model/lang-list
GET /api/lang-list?model=modelNameOrDigest
```

**Arguments:**
```
:model - (required) model digest or model name
```
Model can be identified by digest or by model name. It is recommended to use digest because it is uniquely identifies model. It is possible to use model name, which is more human readable than digest, but if there are multiple models with same name in database than result is undefined.

**Call examples:**
```
http://localhost:4040/api/model/modelOne/lang-list
http://localhost:4040/api/model/649f17f26d67c37b78dde94f79772445/lang-list
http://localhost:4040/api/lang-list?model=modelOne
http://localhost:4040/api/lang-list?model=649f17f26d67c37b78dde94f79772445
```

**Return example:**

*Known issue: There is no "model languages" table in current database, only master language list table `lang_lst`. As result if there are multiple model in same database it is assumed all models have same list of languages.*
```
[
  {
    "LangCode": "EN",
    "Name": "English"
  },
  {
    "LangCode": "FR",
    "Name": "Français"
  }
]
```

