Get model language-specific strings.

Language-specific strings are (code, label) rows from `lang_word` and `model_word` database tables.

**Methods:**
```
GET /api/model/:model/word-list
GET /api/model/:model/word-list/lang/:lang
GET /api/word-list?model=modelNameOrDigest&lang=en
```

**Arguments:**
```
:model - (required) model digest or model name
```
Model can be identified by digest or by model name. It is recommended to use digest because it is uniquely identifies model. It is possible to use model name, which is more human readable than digest, but if there are multiple models with same name in database than result is undefined.
```
:lang - (optional) language code
```
If optional lang argument specified then result in that language else in browser language or model default. If no such language exist then result in model default language or can be empty.

**Call examples:**
```
http://localhost:4040/api/model/modelOne/word-list
http://localhost:4040/api/model/modelOne/word-list/lang/fr-CA
http://localhost:4040/api/word-list?model=modelOne
http://localhost:4040/api/model/_201208171604590148_/word-list
```

**Return example:**

```
{
  "ModelName": "modelOne",
  "ModelDigest": "_201208171604590148_",
  "LangCode": "EN",
  "LangWords": [
    {
      "Code": "all",
      "Label": "All"
    },
    {
      "Code": "max",
      "Label": "Max"
    },
    {
      "Code": "min",
      "Label": "Min"
    },
    {
      "Code": "Sub-value %d",
      "Label": "Sub-value %d"
    },
    {
      "Code": "Read",
      "Label": "Read"
    }
  ],
  "ModelLangCode": "EN",
  "ModelWords": [
    {
      "Code": "Event loop completed",
      "Label": "Event loop completed"
    },
    {
      "Code": "Reading Parameters",
      "Label": "Reading Parameters"
    },
    {
      "Code": "Running Simulation",
      "Label": "Running Simulation"
    },
    {
      "Code": "Start model subvalue",
      "Label": "Start model subvalue"
    },
    {
      "Code": "Writing Output Tables",
      "Label": "Writing Output Tables"
    }
  ]
}
```

