Delete model run results from database, including output table values, input parameters and microdata.

**Method:**
```
DELETE /api/model/:model/run/:run
DELETE /api/model/:model/unlink/run/:run
```

Both methods above produce identical results. First method is more safe to use, it does inside of one transaction.

Second `/unlink/` method is more suitable for UI because it does delete in multiple smaller transactions.
As result UI is more responsive but it can potentially lead to the data corruption in database.
Also this method is asynchronous: it starts run delete return a response immediately.
You need to check the results later by using [GET status of model run](Oms-API-GET-run-status)
or [GET list of model runs](Oms-API-GET-run-list) or other methods to make sure that particular model run deleted
and no longer exist in the list of model runs.

**Arguments:**
```
:model - (required) model digest or model name
```
Model can be identified by digest or by model name. It is recommended to use digest because it is uniquely identifies model. It is possible to use model name, which is more human readable than digest, but if there are multiple models with same name in database than result is undefined.
```
:run - (required) model run digest, run stamp or run name
```
Model run can be identified by run digest, run stamp or run name.
It is recommended to use digest because it is uniquely identifies model run.
Run stamp, if not explicitly specified as model run option,
automatically generated as timestamp string, ex.: 2016_08_17_21_07_55_123.
It is also possible to use name, which is more human readable than digest,
but if there are multiple runs with same name in database than result is undefined.

**Call examples:**

```
curl -v -X DELETE http://localhost:4040/api/model/modelOne/run/Default-4
curl -v -X DELETE http://localhost:4040/api/model/_201208171604590148_/run/05403de52f30f59b050417561914fbb8
curl -v -X DELETE http://localhost:4040/api/model/modelOne/run/2019_01_17_19_59_52_998

curl -v -X DELETE http://localhost:4040/api/model/modelOne/unlink/run/Default-4
```

```
curl -v -X DELETE http://localhost:4040/api/model/modelOne/run/Default-4
*   Trying ::1...
* TCP_NODELAY set
* Connected to localhost (::1) port 4040 (#0)
> DELETE /api/model/modelOne/run/Default-4 HTTP/1.1
> Host: localhost:4040
> User-Agent: curl/7.54.1
> Accept: */*
>
< HTTP/1.1 200 OK
< Content-Location: /api/model/modelOne/run/Default-4
< Date: Fri, 11 Jan 2019 02:25:48 GMT
< Content-Length: 0
<
* Connection #0 to host localhost left intact
```


