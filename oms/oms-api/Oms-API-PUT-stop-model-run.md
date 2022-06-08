Stop model run by killing the process.

This method allow to model model run by sending kill signal to the model process (or to the leading process in case of MPI model run).

*This is a beta version and may change in the future.*

**Method:**
```
PUT /api/run/stop/model/:model/stamp/:stamp
```

Call examples:
```
http://localhost:4040/api/run/stop/model/modelOne/stamp/2016_08_17_21_07_55_123
http://localhost:4040/api/run/stop/model/modelOne/stamp/My-own-run-uniqueStamp
```

**Arguments as URL parameters:**
```
:model - (required) model digest or model name
```
Model can be identified by digest or by model name. It is recommended to use digest because it is uniquely identifies model. It is possible to use model name, which is more human readable than digest, but if there are multiple models with same name in database than result is undefined.
```
:stamp - (required) model run stamp or modeling task run stamp
```
Model run identified by run stamp, which either explicitly specified as part of [request to run the model](Oms-API-POST-run-the-model) call
or automatically generated as timestamp string, ex.: 2016_08_17_21_07_55_123.

**Example:**
```
curl -v -X PUT http://localhost:4040/api/run/stop/model/dd41bca43ea03484916be3088957f2ce/stamp/2022_06_07_16_25_30_105

*   Trying 127.0.0.1:4040...
* Connected to localhost (127.0.0.1) port 4040 (#0)
> PUT /api/run/stop/model/dd41bca43ea03484916be3088957f2ce/stamp/2022_06_07_16_25_30_105 HTTP/1.1
> Host: localhost:4040
> User-Agent: curl/7.79.1
> Accept: */*
>
* Mark bundle as not supporting multiuse
< HTTP/1.1 200 OK
< Content-Location: /api/model/dd41bca43ea03484916be3088957f2ce/run/2022_06_07_16_25_30_105/true
< Date: Tue, 07 Jun 2022 20:25:52 GMT
< Content-Length: 0
<
* Connection #0 to host localhost left intact
```

