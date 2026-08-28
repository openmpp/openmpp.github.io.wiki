POST a request to start database cleanup

User can reduce database file size by invoking database cleanup script, for example: [Linux script to cleanup database file](https://github.com/openmpp/go/blob/master/etc/db-cleanup_linux.sh).

**Method:**
```
POST /api/admin/db-cleanup/:path
POST /api/admin/db-cleanup?path=dir/sub-dir/model.sqlite
POST /api/admin/db-cleanup/:path/name/:name
POST /api/admin/db-cleanup/:path/name/:name/digest/:digest
POST /api/admin/db-cleanup/:path/lang/:lang
```

**Arguments:**
```
:path   - (required) path to model database file
:name   - (optional) model name
:digest - (optional) model digest
:lang   - (optional) language code for dbcopy log messages
```
Path must be relative to `models/bin` folder.
If there any sub-folders in the path then `/` slashes must be replaced with `*` stars.

Path, model name and model digest are passed as an arguments to the database cleanup script.

If optional `lang` argument specified then it is used for `dbcopy` log messages, for example:
````
dbcopy -m RiskPaths -OpenM.MessageLanguage fr-CA
````

**Call examples:**

```
curl -v -X POST http://localhost:4040/api/admin/db-cleanup/RiskPaths.sqlite

curl -v -X POST http://localhost:4040/api/admin/db-cleanup?path=OncoSimX/v3.6.5.2/OncoSimX-allcancers.sqlite

curl -v -X POST http://localhost:4040/api/admin/db-cleanup/OncoSimX*v3.6.5.2*OncoSimX-allcancers.sqlite/name/OncoSimX-AllCancers

curl -v -X POST http://localhost:4040/api/admin/db-cleanup/RiskPaths.sqlite/name/RiskPaths/digest/d90e1e9a49a06d972ecf1d50e684c62b
```
*Note: You may need to do an URL encoding of your path query parameter: `path=OncoSimX%2Fv3.6.5.2%2FOncoSimX-allcancers.sqlite`*

For example:
```
curl -v -X POST http://localhost:4040/api/admin/db-cleanup/RiskPaths.sqlite

*   Trying [::1]:4040...
* Connected to localhost (::1) port 4040
> POST /api/admin/db-cleanup/RiskPaths.sqlite HTTP/1.1
> Host: localhost:4040
> User-Agent: curl/8.4.0
> Accept: */*
>
< HTTP/1.1 200 OK
< Content-Type: application/json
< Date: Sat, 09 Mar 2024 05:15:49 GMT
< Content-Length: 82
<
{"LogFileName":"db-cleanup.2024_03_09_00_15_49_684.RiskPaths.sqlite.console.txt"}

```

