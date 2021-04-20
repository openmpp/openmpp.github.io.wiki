Delete persistent views for the model from user home directory on the server.

This method only avaliable:
* if server started in a single user mode
* if server configured to save a user data in home directory

It does delete persistent user views JSON file from user home directory on the server.
If such file does not exist then method does nothing and return success.

*This is a beta version and may change in the future.*

**Method:**
```
DELETE /api/user/view/model/:model
```
For example:
```
curl -v -X DELETE http://localhost:4040/api/user/view/model/modelOne
```

**Arguments:**
```
:model - (required) model digest or model name
```
Model can be identified by digest or by model name.
It is recommended to use digest because it is uniquely identifies model.
It is possible to use model name, which is more human readable than digest, but if there are multiple models with same name in database then result is undefined.

**Example:**

```
curl -v -X DELETE http://localhost:4040/api/user/view/model/modelOne

*   Trying ::1...
* TCP_NODELAY set
*   Trying 127.0.0.1...
* TCP_NODELAY set
* Connected to localhost (127.0.0.1) port 4040 (#0)
> DELETE /api/user/view/model/modelOne HTTP/1.1
> Host: localhost:4040
> User-Agent: curl/7.55.1
> Accept: */*
>
< HTTP/1.1 200 OK
< Content-Location: /api/user/view/model/modelOne
< Content-Type: text/plain
< Date: Tue, 20 Apr 2021 01:41:22 GMT
< Content-Length: 0
<
* Connection #0 to host localhost left intact
```
