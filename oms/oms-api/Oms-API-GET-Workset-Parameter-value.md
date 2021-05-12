Read a "page" of parameter values from workset.

Page is part of parameter values defined by zero-based "start" row number and row count.
If row count <= 0 then all rows returned.

Dimension(s) and enum-based parameters returned as enum codes.

**Methods:**
```
GET /api/model/:model/workset/:set/parameter/:name/value
GET /api/model/:model/workset/:set/parameter/:name/value/start/:start
GET /api/model/:model/workset/:set/parameter/:name/value/start/:start/count/:count
GET /api/workset-parameter-value?model=modelNameOrDigest&set=setName&name=parameterName&start=0&count=100
```

**Arguments:**
```
:model - (required) model digest or model name
```
Model can be identified by digest or by model name. It is recommended to use digest because it is uniquely identifies model. It is possible to use model name, which is more human readable than digest, but if there are multiple models with same name in database than result is undefined.
```
:set - (required) workset name
```
Workset is uniquely identified by name (inside the model). Different models can have worksets with same name, i.e. each model can have workset with name "Default".
```
:name - (required) parameter name
```
```
:start - (optional) start "page" row number, zero-based.
:count - (optional) "page" size, number of rows to select.
```
By default oms service selects 100 rows (it can be configured). If count <= 0 specified then all rows selected.

**Call examples:**
```
http://localhost:4040/api/model/modelOne/workset/modelOne_other/parameter/ageSex/value
http://localhost:4040/api/model/modelOne/workset/modelOne_other/parameter/ageSex/value/start/2
http://localhost:4040/api/model/modelOne/workset/modelOne_other/parameter/ageSex/value/start/2/count/4
http://localhost:4040/api/model/_201208171604590148_/workset/modelOne_set/parameter/ageSex/value
http://localhost:4040/api/workset-parameter-value?model=modelOne&set=modelOne_other&name=ageSex
http://localhost:4040/api/workset-parameter-value?model=modelOne&set=modelOne_other&name=ageSex&start=0
http://localhost:4040/api/workset-parameter-value?model=modelOne&set=modelOne_other&name=ageSex&start=0&count=100
```

**Return example:**
```
[{"Dims":["10-20","M"],"IsNull":false,"Value":1.1,"SubId":0}
,{"Dims":["10-20","F"],"IsNull":false,"Value":1.2,"SubId":0}
,{"Dims":["20-30","M"],"IsNull":false,"Value":1.3,"SubId":0}
,{"Dims":["20-30","F"],"IsNull":false,"Value":1.4,"SubId":0}
,{"Dims":["30-40","M"],"IsNull":false,"Value":1.5,"SubId":0}
,{"Dims":["30-40","F"],"IsNull":false,"Value":1.6,"SubId":0}
,{"Dims":["40+","M"],"IsNull":false,"Value":1.7,"SubId":0}
,{"Dims":["40+","F"],"IsNull":false,"Value":1.8,"SubId":0}
]
```
