PUT a request to shutdown web-service.

This method shutdown web-service.
It is expected to close connection and does not return any response, as result client (ex.: browser AJAX) would return an error.

*This is a beta version and may change in the future.*

**Method:**
```
PUT /api/admin/shutdown
```

**Example:**
```
curl -v -X PUT http://localhost:4040/api/admin/shutdown

*   Trying ::1...
* TCP_NODELAY set
*   Trying 127.0.0.1...
* TCP_NODELAY set
* Connected to localhost (127.0.0.1) port 4040 (#0)
> PUT /api/admin/shutdown HTTP/1.1
> Host: localhost:4040
> User-Agent: curl/7.55.1
> Accept: */*
>
< HTTP/1.1 200 OK
< Date: Tue, 14 Apr 2020 01:33:18 GMT
< Content-Length: 18
< Content-Type: text/plain; charset=utf-8
< Connection: close
<
Shutdown completed* Closing connection 0
```

