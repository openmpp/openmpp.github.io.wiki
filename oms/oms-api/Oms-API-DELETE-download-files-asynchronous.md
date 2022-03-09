DELETE download files from the server asynchronously.

This method only avaliable if server configured to create downloads for user.

*This is a beta version and may change in the future.*

Download can be initiated through UI or by direct API call:
* [POST initiate model download](Oms-API-POST-download-model-initiate)
* [POST initiate model run download](Oms-API-POST-download-model-run-initiate)
* [POST initiate model download](Oms-API-POST-download-model-workset-initiate)

For each above method `oms` service will create:
* download archive, for example: `RiskPaths.run.102.zip`
* model run `.csv` files for parameters and output tables in `RiskPaths.run.102` folder
* model run `.json` metadata files

This method will initiate deleting of download files from the server.
Actual delete performed in background and results can be checked through log file.

**Method:**
```
DELETE /api/download/start/delete/:folder
```

**Arguments:**
```
:folder - (required) download folder file name, for example: `RiskPaths.run.102`
```

**Call example:**
```
curl -v -X DELETE http://localhost:4040/api/download/start/delete/RiskPaths.run.102
```
