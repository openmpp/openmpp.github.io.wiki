On start oms web-service scan models directory tree (by default it `models/bin` directory and sub-directories) to collect all models metadata from *.sqlite database files. If we want to add, remove or overwrite model.sqlite database file(s) then it is necessary:

* close model.sqlite file(s) by [POST a request to close models catalog](Oms-API-POST-close-models-catalog)
* refresh list of models by [POST a request to refresh models catalog](Oms-API-POST-refresh-models-catalog)

*This is a beta version and may change in the future.*

**Method:**
```
POST /api/admin/all-models/refresh
```

For example:
```
curl -v -X POST http://localhost:4040/api/admin/all-models/refresh

*   Trying ::1...
* TCP_NODELAY set
*   Trying 127.0.0.1...
* TCP_NODELAY set
* Connected to localhost (127.0.0.1) port 4040 (#0)
> POST /api/admin/all-models/refresh HTTP/1.1
> Host: localhost:4040
> User-Agent: curl/7.54.1
> Accept: */*
>
< HTTP/1.1 200 OK
< Content-Location: /api/admin/all-models/refresh/models/bin
< Date: Tue, 18 March 2019 01:02:27 GMT
< Content-Length: 0
<
* Connection #0 to host localhost left intact
```


