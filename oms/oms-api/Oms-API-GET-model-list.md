Get list of the models.

**Method:**
```
GET /api/model-list
```

**Call example:**
```
http://localhost:4040/api/model-list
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
```
