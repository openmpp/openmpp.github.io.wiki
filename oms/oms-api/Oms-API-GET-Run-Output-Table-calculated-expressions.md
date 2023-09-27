Read a "page" of output table calculated expression(s) values from model run.

Read output table expression(s) and calculate additrional measures.
Measures calculated as one of the following:
- for each table expression calculate one of: avg, sum, count, max, min, var, sd, se, cv
- as arbitrary aggreagated expressions provided as comma separated list

Page is part of output table values defined by zero-based "start" row number and row count.
If row count <= 0 then all rows returned.

Dimension(s) returned as enum codes or as string values if dimension type is simple (integer or boolean).

**Methods:**
```
GET /api/model/:model/run/:run/table/:name/calc/:calc
GET /api/model/:model/run/:run/table/:name/calc/:calc/start/:start
GET /api/model/:model/run/:run/table/:name/calc/:calc/start/:start/count/:count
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
```
:start - (optional) start "page" row number, zero-based.
:count - (optional) "page" size, number of rows to select, if count <= 0 then all rows selected.
```

**Call examples:**
```
http://localhost:4040/api/model/RiskPaths/run/RiskPaths_Default/table/T04_FertilityRatesByAgeGroup/calc/se
http://localhost:4040/api/model/_201208171604590148_/run/f172e98da17beb058f30f11768053456/table/salarySex/calc/se/start/2
http://localhost:4040/api/model/_201208171604590148_/run/f172e98da17beb058f30f11768053456/table/salarySex/calc/se/start/2/count/4

http://localhost:4040/api/model/_201208171604590148_/run/2019_01_17_19_59_52_998/table/salarySex/calc/se

http://localhost:4040/api/model/modelOne/run/Default/table/salarySex/calc/avg
http://localhost:4040/api/model/modelOne/run/Default/table/salarySex/calc/sum
http://localhost:4040/api/model/modelOne/run/Default/table/salarySex/calc/count
http://localhost:4040/api/model/modelOne/run/Default/table/salarySex/calc/min
http://localhost:4040/api/model/modelOne/run/Default/table/salarySex/calc/max
http://localhost:4040/api/model/modelOne/run/Default/table/salarySex/calc/var
http://localhost:4040/api/model/modelOne/run/Default/table/salarySex/calc/sd
http://localhost:4040/api/model/modelOne/run/Default/table/salarySex/calc/se
http://localhost:4040/api/model/modelOne/run/Default/table/salarySex/calc/cv

http://localhost:4040/api/model/modelOne/run/Default-4/table/salarySex/calc/OM_AVG(acc0),2*SQRT(OM_SUM(acc1)-OM_SD(acc0))
```

**Return example:**

`CalcId` contains output table expression id's: `0 <= ExprId < 1200` or id's of calculated values: `ExprId + 1200`.
For example, id of calculated value `SE(Expr2)` is: `CalcId = 1202`

```
[
  {
    "Dims": [
      "[40,∞)",
      "US_FIRST_UNION_PERIOD2"
    ],
    "IsNull": false,
    "Value": 0,
    "CalcId": 0,
    "RunDigest": "3fc58673797ea1a7ebc4329c35c7676c"
  },
  {
    "Dims": [
      "[40,∞)",
      "US_AFTER_FIRST_UNION"
    ],
    "IsNull": false,
    "Value": 0,
    "CalcId": 0,
    "RunDigest": "3fc58673797ea1a7ebc4329c35c7676c"
  },
  {
    "Dims": [
      "[40,∞)",
      "US_SECOND_UNION"
    ],
    "IsNull": false,
    "Value": 0,
    "CalcId": 0,
    "RunDigest": "3fc58673797ea1a7ebc4329c35c7676c"
  },
  {
    "Dims": [
      "[40,∞)",
      "US_AFTER_SECOND_UNION"
    ],
    "IsNull": false,
    "Value": 0,
    "CalcId": 0,
    "RunDigest": "3fc58673797ea1a7ebc4329c35c7676c"
  },
  {
    "Dims": [
      "(-∞,15)",
      "US_NEVER_IN_UNION"
    ],
    "IsNull": true,
    "Value": 0,
    "CalcId": 1200,
    "RunDigest": "3fc58673797ea1a7ebc4329c35c7676c"
  },
  {
    "Dims": [
      "(-∞,15)",
      "US_FIRST_UNION_PERIOD1"
    ],
    "IsNull": true,
    "Value": 0,
    "CalcId": 1200,
    "RunDigest": "3fc58673797ea1a7ebc4329c35c7676c"
  },
  {
    "Dims": [
      "(-∞,15)",
      "US_FIRST_UNION_PERIOD2"
    ],
    "IsNull": true,
    "Value": 0,
    "CalcId": 1200,
    "RunDigest": "3fc58673797ea1a7ebc4329c35c7676c"
  },
  {
    "Dims": [
      "(-∞,15)",
      "US_AFTER_FIRST_UNION"
    ],
    "IsNull": true,
    "Value": 0,
    "CalcId": 1200,
    "RunDigest": "3fc58673797ea1a7ebc4329c35c7676c"
  }
]
```

