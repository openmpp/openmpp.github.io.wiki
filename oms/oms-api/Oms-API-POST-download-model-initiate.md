POST model download request: server will prepare entire model data for download.

This method only avaliable if server configured to create downloads for user.

*This is a beta version and may change in the future.*

As result of this call `oms` service will create:
* download archive, for example: `RiskPaths.zip`
* model run `.csv` files for parameters and output tables in `RiskPaths` folder
* model run `.json` metadata files

**Method:**
```
POST /api/download/model/:model
```

**Arguments:**
```
:model - (required) model digest or model name
```
Model can be identified by digest or by model name. It is recommended to use digest because it is uniquely identifies model. It is possible to use model name, which is more human readable than digest, but if there are multiple models with same name in database than result is undefined.

**Call examples:**
```
curl -v -X POST http://localhost:4040/api/download/model/modelOne
curl -v -X POST http://localhost:4040/api/download/model/c87bd08cc86da61332336384a491203b
```
