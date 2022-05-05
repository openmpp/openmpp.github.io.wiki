DELETE upload files from the server asynchronously.

This method only avaliable if server configured to create uploads for user.

*This is a beta version and may change in the future.*

Upload can be initiated through UI or by direct API call:
* [POST initiate model run upload](Oms-API-POST-upload-model-run-initiate)
* [POST initiate workset upload](Oms-API-POST-upload-workset-initiate)

As result of workset upload `oms` service does:
* upload archive, for example: `RiskPaths.set.New-Data.zip`
* extract workset `.csv` files with parameters into `RiskPaths.set.New-Data` folder
* extract workset `.json` metadata file
* create new or update existing New-Data workset in RiskPaths model database

This method will initiate deleting of upload files from the server.
Actual delete performed in background and results can be checked through log file.

**Method:**
```
DELETE /api/upload/start/delete/:folder
```

**Arguments:**
```
:folder - (required) upload folder file name, for example: RiskPaths.set.New-Data
```

**Call example:**
```
curl -v -X DELETE http://localhost:4040/api/upload/start/delete/RiskPaths.set.New-Data
```
