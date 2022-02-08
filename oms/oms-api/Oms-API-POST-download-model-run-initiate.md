POST model run download request: server will prepare model run data for download.

This method only avaliable if server configured to create downloads for user.

*This is a beta version and may change in the future.*

As result of this call `oms` service will create:
* download archive, for example: `RiskPaths.run.102.zip`
* model run `.csv` files for parameters and output tables in `RiskPaths.run.102` folder
* model run `.json` metadata files

**Method:**
```
POST /api/download/model/:model/run/:run
POST /api/download/model/:model/run/:run/csv-bom
POST /api/download/model/:model/run/:run/no-acc
POST /api/download/model/:model/run/:run/no-acc/csv-bom
```

If `csv-bom` method is used then CSV files will contain UTF-8 byte order mark (BOM).
Byte order mark may be neccessary for some programs (e.g. Microsoft Excel) to correctly process UTF-8 files.

**Arguments:**
```
:model - (required) model digest or model name
```
Model can be identified by digest or by model name. It is recommended to use digest because it is uniquely identifies model. It is possible to use model name, which is more human readable than digest, but if there are multiple models with same name in database than result is undefined.
```
:run - (required) model run digest or run stamp or run name
```
Model run can be identified by run digest, run stamp or run name.
It is recommended to use digest because it is uniquely identifies model run.
Run stamp, if not explicitly specified as model run option,
automatically generated as timestamp string, ex.: 2016_08_17_21_07_55_123.
It is also possible to use name, which is more human readable than digest,
but if there are multiple runs with same name in database than result is undefined.

Use `no-acc` method option to produce download faster.
By default this method create full Model-run.zip archive, which allow you to copy run results into desktop database
by [using dbcopy utilty](Model-Data-Get-and-Set-Quick-Start#use-dbcopy-export-entire-model-into-csv-files)
or even transfer it to the other server.

If you want only to analyze run output CSV files then it maybe better to download run results without accumulators (a.k.a. sub-samples or sub-values)
and include only output table expressions.
For example, if you are only interested in output average value and don't want to analyze 32 sub-values (sub-samples) then use `no-acc` option.

**Call examples:**
```
curl -v -X POST http://localhost:4040/api/download/model/modelOne/run/Default
curl -v -X POST http://localhost:4040/api/download/model/c87bd08cc86da61332336384a491203b/run/Default
curl -v -X POST http://localhost:4040/api/download/model/c87bd08cc86da61332336384a491203b/run/3f26c4492bad08b9d6c8373719ff53e7

curl -v -X POST http://localhost:4040/api/download/model/modelOne/run/Default/no-acc
curl -v -X POST http://localhost:4040/api/download/model/modelOne/run/Default/no-acc/csv-bom
```
