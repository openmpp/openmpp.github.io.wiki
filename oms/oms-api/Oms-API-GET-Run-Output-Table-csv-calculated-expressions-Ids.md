Calculate and read output table expression(s) values from model run as csv file.

Read output table expressions, calculate additional measure for each expression and get it as
response stream UTF-8 outputTable.csv file attachment, optionally starts with byte order mark (BOM).

Measures calculated as one of the following:
- for each table expression calculate one of: avg, sum, count, max, min, var, sd, se, cv
- as arbitrary aggreagated expressions provided as comma separated list

Dimension(s) returned as enum id's.

**Methods:**
```
GET /api/model/:model/run/:run/table/:name/calc/:calc/csv-id
GET /api/model/:model/run/:run/table/:name/calc/:calc/csv-id-bom
```

**Arguments:**
```
:model - (required) model digest or model name
```
Model can be identified by digest or by model name. It is recommended to use digest because it is uniquely identifies model. It is possible to use model name, which is more human readable than digest, but if there are multiple models with same name in database than result is undefined.
```
:run - (required) model run digest, run stamp or run name
```
Model run can be identified by run digest, run stamp or run name.
It is recommended to use digest because it is uniquely identifies model run.
Run stamp, if not explicitly specified as model run option,
automatically generated as timestamp string, ex.: 2016_08_17_21_07_55_123.
It is also possible to use name, which is more human readable than digest,
but if there are multiple runs with same name in database than result is undefined.
```
:name - (required) output table name
```
```
:calc - (required) name of additional measure to calculate
```
Additional measure must be one of:
* `avg  ` mean of expression sub-values
* `sum  ` sum of expression sub-values
* `count` count of expression sub-values (excluding NULL's)
* `max  ` maximum of expression sub-values
* `min  ` minimum of expression sub-values
* `var  ` variance of expression sub-values
* `sd   ` standard deviation of expression sub-values
* `se   ` standard error of expression sub-values
* `cv   ` coefficient of variation of expression sub-values
Or a list of comma-separated aggreagated expressions, for example: OM_AVG(acc0) , 2 * SQRT(OM_SUM(acc1) - OM_SD(acc0))

**Call examples:**
```
http://localhost:4040/api/model/RiskPaths/run/RiskPaths_Default/table/T04_FertilityRatesByAgeGroup/calc/avg/csv-id
http://localhost:4040/api/model/RiskPaths/run/RiskPaths_Default/table/T04_FertilityRatesByAgeGroup/calc/sd/csv-id-bom
http://localhost:4040/api/model/_201208171604590148_/run/f172e98da17beb058f30f11768053456/table/salarySex/calc/se/csv-id
http://localhost:4040/api/model/_201208171604590148_/run/2019_01_17_19_59_52_998/table/salarySex/calc/cv/csv-id-bom

http://localhost:4040/api/model/modelOne/run/Default-4/table/salarySex/calc/OM_AVG(acc0),2*SQRT(OM_SUM(acc1)-OM_SD(acc0))/csv-id
```

**Return example:**

`calc_id` column contains output table expression id's: `0 <= expr_id < 1200` or id's of calculated values: `expr_id + 1200`.
For example, id of calculated value `SE(Expr2)` is: `calc_id = 1202`

```
run_id,calc_id,Dim0,Dim1,calc_value
1202,0,0,0,0
1202,0,0,1,null
1202,0,0,2,null
1202,0,0,3,null
1202,0,0,4,null
1202,0,0,5,null
1202,0,1,0,0.0176839369500338
1202,0,1,1,0.25822689324386
1202,0,1,2,null
1202,0,1,3,0
1202,0,1,4,null
1202,0,1,5,null
1202,0,2,0,0.0493525745820556
1202,0,2,1,0.747626969268764
1202,0,2,2,0.227914944673025
1202,0,2,3,0.0748157394272447
1202,0,2,4,0.203577675329247
...........................
........ truncated ........ 
...........................
```

