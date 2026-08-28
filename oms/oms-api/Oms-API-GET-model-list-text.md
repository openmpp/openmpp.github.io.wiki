Get model list including text (description and notes).

**Methods:**
```
GET /api/model-list/text
GET /api/model-list/text/lang/:lang
```

**Arguments:**
```
:lang - (optional) language code
```
If optional `lang` argument specified then result in that language else in browser language or model default.
If no such language exist then result in model default language or can be empty.

**Call examples:**
```
http://localhost:4040/api/model-list/text
http://localhost:4040/api/model-list/text/lang/en
```

**Return example:**
```
[
  {
    "Model": {
      "ModelId": 101,
      "Name": "NewCaseBased",
      "Digest": "be31709dbf963f5328800ece46e4954f",
      "Type": 0,
      "Version": "1.0.0.0",
      "CreateDateTime": "2026-03-25 17:56:32.539",
      "DefaultLangCode": "EN"
    },
    "DescrNote": {
      "LangCode": "EN",
      "Descr": "Simple case-based model",
      "Note": "This model can serve as a starting point for more complex case-based models."
    },
    "Dir": ".",
    "DbPath": "NewCaseBased.sqlite",
    "IsIni": true,
    "Extra": {
      "ModelDoc": [
        {
          "LangCode": "EN",
          "Link": "NewCaseBased.doc.EN.html"
        }
      ]
    },
    "PubLst": "",
    "DocDir": ""
  },
  {
    "Model": {
      "ModelId": 101,
      "Name": "RiskPaths",
      "Digest": "d976aa2fb999f097468bb2ea098c4daf",
      "Type": 0,
      "Version": "3.0.0.0",
      "CreateDateTime": "2026-06-18 23:47:40.646",
      "DefaultLangCode": "EN"
    },
    "DescrNote": {
      "LangCode": "EN",
      "Descr": "An illustrative microsimulation model of fertility behaviour in a political transition",
      "Note": ""
    },
    "Dir": "RiskPaths-3.0.0.0",
    "DbPath": "RiskPaths-3.0.0.0/RiskPaths.sqlite",
    "IsIni": true,
    "Extra": {
      "ModelDoc": [
        {
          "LangCode": "EN",
          "Link": "RiskPaths-3.0.0.0/RiskPaths.doc.EN.html"
        },
        {
          "LangCode": "FR",
          "Link": "RiskPaths-3.0.0.0/RiskPaths.doc.FR.html"
        }
      ]
    },
    "PubLst": "RiskPaths-3.0.0.0/RiskPaths.publish.lst",
    "DocDir": "RiskPaths-3.0.0.0"
  }
]
```
