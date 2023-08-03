POST a request to pause or to resume model runs queue processing.

**Important:** This method is pausing or resuming **all** jobs in the queue, not only the jobs coming from a particular web-service.

For example if there are 3 web-services: `localhost:5050`, `localhost:4040`, `localhost:3030` are sharing the same job queue then:
```
curl -v -X POST http://localhost:4040/api/admin/jobs-pause/TRUE
```
would pause jobs from **all** 3 web-services, not only from `localhost:4040`.

*This is a beta version and may change in the future.*

**Method:**
```
POST /api/admin/jobs-pause/:pause
```

**Arguments:**
```
:pause - (required) boolean value to pause or resume model runs queue processing.
```
It must be one of: 1, t, T, TRUE, true, True, 0, f, F, FALSE, false, False. Any other value returns an error.

**Call examples:**
```
curl -v -X POST http://localhost:4040/api/admin/jobs-pause/true
curl -v -X POST http://localhost:4040/api/admin/jobs-pause/1
curl -v -X POST http://localhost:4040/api/admin/jobs-pause/0
curl -v -X POST http://localhost:4040/api/admin/jobs-pause/false
```

**Example:**

````
curl -v -X POST http://localhost:4040/api/admin/jobs-pause/1

*   Trying 127.0.0.1:4040...
* Connected to localhost (127.0.0.1) port 4040 (#0)
> POST /api/admin/jobs-pause/1 HTTP/1.1
> Host: localhost:4040
> User-Agent: curl/7.83.1
> Accept: */*
>
* Mark bundle as not supporting multiuse
< HTTP/1.1 200 OK
< Content-Location: /api/admin/jobs-pause/true
< Content-Type: text/plain
< Date: Fri, 22 Jul 2022 03:32:49 GMT
< Content-Length: 0
<
* Connection #0 to host localhost left intact
````
