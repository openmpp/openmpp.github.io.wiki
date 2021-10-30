Copy and insert new parameter values and parameter value notes from one workset to another.

If parameter with that name already exist in workset then error returned.
There is similar method [PATCH merge parameter from workset to another](Oms-API-PATCH-merge-parameter-from-workset)
which does insert new or replace existing parameter.

* Workset is a set of model input parameters (a.k.a. "scenario" input).
* Workset can be used to run the model.
* Workset must be read-only in order to run the model with this set of input parameters.
* If user want to edit this set input parameters it must be read-write (not read-only status).

**Method:**
```
PUT /api/model/:model/workset/:set/copy/parameter/:name/from-workset/:from-set
```

**Arguments:**
```
:model - (required) model digest or model name
```
Model can be identified by digest or by model name. It is recommended to use digest because it is uniquely identifies model.
It is possible to use model name, which is more human readable than digest, but if there are multiple models with same name in database than result is undefined.
```
:set - (required) destination workset name
```
Workset is uniquely identified by name (inside the model). Different models can have worksets with same name, i.e. each model can have workset with name "Default".
Destination workset must be in read-write state (editable), use [POST update workset read-only status](Oms-API-POST-update-workset-readonly) method to make workset editable.
```
:name - (required) parameter name
```
If parameter with that name already exist in workset then error returned.
You can delete parameter from workset by [DELETE parameter from workset](Oms-API-DELETE-workset-parameter) method.
```
:from-set - (required) source workset name
```
Source workset must be in read-only state.

**Call examples:**
```
curl -v -X PUT http://localhost:4040/api/model/modelOne/workset/set2/copy/parameter/ageSex/from-workset/modelOne_other
curl -v -X PUT http://localhost:4040/api/model/_201208171604590148_/workset/set2/copy/parameter/ageSex/from-workset/modelOne_other
```

```
curl -v -X PUT http://localhost:4040/api/model/modelOne/workset/set2/copy/parameter/ageSex/from-workset/modelOne_other

*   Trying ::1...
* TCP_NODELAY set
*   Trying 127.0.0.1...
* TCP_NODELAY set
* Connected to localhost (127.0.0.1) port 4040 (#0)
> PUT /api/model/modelOne/workset/set2/copy/parameter/ageSex/from-workset/modelOne_other HTTP/1.1
> Host: localhost:4040
> User-Agent: curl/7.54.1
> Accept: */*
>
< HTTP/1.1 200 OK
< Content-Location: /api/model/modelOne/workset/set2/parameter/ageSex
< Date: Mon, 31 Dec 2018 19:50:05 GMT
< Content-Length: 0
<
* Connection #0 to host localhost left intact
```


