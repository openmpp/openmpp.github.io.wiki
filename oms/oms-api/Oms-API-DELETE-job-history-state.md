DELETE state of model run job from history.

This method delete a history record of model run job.
It does NOT delete actual model run data, output tables and run parameters are NOT deleted from database.
Only history record of model run job is deleted.

It is a convenient method for deleting a history of failed model runs.

*This is a beta version and may change in the future.*

**Method:**
```
DELETE /api/service/job/delete/history/:job
```

**Arguments:**
```
:job - (required) model run submission time stamp
```

**Call example:**
```
curl -v -X DELETE http://localhost:4040/api/service/job/delete/history/2022_09_13_23_20_50_995

*   Trying 127.0.0.1:4040...
* Connected to localhost (127.0.0.1) port 4040 (#0)
> DELETE /api/service/job/delete/history/2022_09_13_23_20_50_995 HTTP/1.1
> Host: localhost:4040
> User-Agent: curl/7.83.1
> Accept: */*
>
* Mark bundle as not supporting multiuse
< HTTP/1.1 200 OK
< Content-Location: /api/service/job/delete/history/2022_09_13_23_20_50_995
< Date: Wed, 14 Sep 2022 03:24:17 GMT
< Content-Length: 0
<
* Connection #0 to host localhost left intact
````

