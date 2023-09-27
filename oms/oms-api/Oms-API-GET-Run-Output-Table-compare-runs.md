Read a "page" of output table values and compare model runs.

Comparison can be calculated as one of the following:
- for each table expression use one of: `diff`, `ratio` or `percent` comparison between `[base]` and `[variant]` model runs.
- use comma separated list of comparison expressions between `[base]` and `[variant]` or simple expression for each run.

Page is part of output table values defined by zero-based "start" row number and row count.
If row count <= 0 then all rows returned.

Dimension(s) returned as enum codes or as string values if dimension type is simple (integer or boolean).

**Methods:**
```
GET /api/model/:model/run/:run/table/:name/compare/:compare/variant/:variant
GET /api/model/:model/run/:run/table/:name/compare/:compare/variant/:variant/start/:start
GET /api/model/:model/run/:run/table/:name/compare/:compare/variant/:variant/start/:start/count/:count
```

**Arguments:**
```
:model - (required) model digest or model name
```
Model can be identified by digest or by model name. It is recommended to use digest because it is uniquely identifies model. It is possible to use model name, which is more human readable than digest, but if there are multiple models with same name in database than result is undefined.
```
:run     - (required) base model run digest, run stamp or run name
:variant - (required) variant model run digest, run stamp or run name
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
:compare - (required) comparison to calculate
```
* `diff   ` differenece of values between variant and base run, e.g.: `Expr0[variant] - Expr0[base]`
* `ratio  ` ratio of values between variant and base run, e.g.: `Expr0[variant] / Expr0[base]`
* `percent` ratio multipled by 100
Or a list of comma-separated expressions, for example: `expr0, expr1[variant] + expr2[base]`
```
:start - (optional) start "page" row number, zero-based.
:count - (optional) "page" size, number of rows to select, if count <= 0 then all rows selected.
```

**Call examples:**
```
http://localhost:4040/api/model/modelOne/run/Default/table/salarySex/compare/diff/variant/Default-4
http://localhost:4040/api/model/modelOne/run/Default/table/salarySex/compare/ratio/variant/Default-4
http://localhost:4040/api/model/modelOne/run/Default/table/salarySex/compare/percent/variant/Default-4

http://localhost:4040/api/model/modelOne/run/Default/table/salarySex/compare/ratio/variant/Default-4/start/2
http://localhost:4040/api/model/modelOne/run/Default/table/salarySex/compare/ratio/variant/Default-4/start/2/count/4

http://localhost:4040/api/model/modelOne/run/Default/table/salarySex/compare/expr0%2Cexpr1%5Bvariant%5D%2Bexpr2%5Bbase%5D/variant/Default-4
```
*Note:* above `expr0%2Cexpr1%5Bvariant%5D%2Bexpr2%5Bbase%5D` is URL encoded: `expr0,expr1[variant]+expr2[base]`.

**Example:**

In output below `CalcId` contains output table expression id's: `0 <= ExprId < 1200` or id's of calculated values: `ExprId + 1200`.
For example, id of calculated value `Expr2[variant] - Expr2[base]` is: `CalcId = 1202`

```
curl http://localhost:4040/api/model/modelOne/run/Default/table/salarySex/compare/ratio/variant/Default-4

[{
        "Dims": ["L", "M"],
        "IsNull": false,
        "Value": 50,
        "CalcId": 0,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["L", "F"],
        "IsNull": false,
        "Value": 60,
        "CalcId": 0,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["L", "all"],
        "IsNull": false,
        "Value": 1,
        "CalcId": 0,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["M", "M"],
        "IsNull": false,
        "Value": 51.599999999999994,
        "CalcId": 0,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["M", "F"],
        "IsNull": false,
        "Value": 62,
        "CalcId": 0,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["M", "all"],
        "IsNull": false,
        "Value": 2,
        "CalcId": 0,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["H", "M"],
        "IsNull": false,
        "Value": 53.2,
        "CalcId": 0,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["H", "F"],
        "IsNull": false,
        "Value": 64,
        "CalcId": 0,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["H", "all"],
        "IsNull": false,
        "Value": 3,
        "CalcId": 0,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["L", "M"],
        "IsNull": false,
        "Value": 0,
        "CalcId": 1,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["L", "F"],
        "IsNull": false,
        "Value": 1,
        "CalcId": 1,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["L", "all"],
        "IsNull": false,
        "Value": 800,
        "CalcId": 1,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["M", "M"],
        "IsNull": false,
        "Value": 1,
        "CalcId": 1,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["M", "F"],
        "IsNull": false,
        "Value": 2,
        "CalcId": 1,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["M", "all"],
        "IsNull": false,
        "Value": 801,
        "CalcId": 1,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["H", "M"],
        "IsNull": false,
        "Value": 2,
        "CalcId": 1,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["H", "F"],
        "IsNull": false,
        "Value": 3,
        "CalcId": 1,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["H", "all"],
        "IsNull": false,
        "Value": 802,
        "CalcId": 1,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["L", "M"],
        "IsNull": false,
        "Value": 50,
        "CalcId": 2,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["L", "F"],
        "IsNull": false,
        "Value": 61,
        "CalcId": 2,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["L", "all"],
        "IsNull": false,
        "Value": 801,
        "CalcId": 2,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["M", "M"],
        "IsNull": false,
        "Value": 52.599999999999994,
        "CalcId": 2,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["M", "F"],
        "IsNull": false,
        "Value": 64,
        "CalcId": 2,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["M", "all"],
        "IsNull": false,
        "Value": 803,
        "CalcId": 2,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["H", "M"],
        "IsNull": false,
        "Value": 55.2,
        "CalcId": 2,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["H", "F"],
        "IsNull": false,
        "Value": 67,
        "CalcId": 2,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["H", "all"],
        "IsNull": false,
        "Value": 805,
        "CalcId": 2,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["L", "M"],
        "IsNull": false,
        "Value": 0,
        "CalcId": 3,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["L", "F"],
        "IsNull": false,
        "Value": 60,
        "CalcId": 3,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["L", "all"],
        "IsNull": false,
        "Value": 800,
        "CalcId": 3,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["M", "M"],
        "IsNull": false,
        "Value": 51.599999999999994,
        "CalcId": 3,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["M", "F"],
        "IsNull": false,
        "Value": 124,
        "CalcId": 3,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["M", "all"],
        "IsNull": false,
        "Value": 1602,
        "CalcId": 3,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["H", "M"],
        "IsNull": false,
        "Value": 106.4,
        "CalcId": 3,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["H", "F"],
        "IsNull": false,
        "Value": 192,
        "CalcId": 3,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["H", "all"],
        "IsNull": false,
        "Value": 2406,
        "CalcId": 3,
        "RunDigest": "ca663651953bae94d0afdf71edba4c91"
    }, {
        "Dims": ["L", "M"],
        "IsNull": false,
        "Value": 50,
        "CalcId": 0,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["L", "F"],
        "IsNull": false,
        "Value": 60,
        "CalcId": 0,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["L", "all"],
        "IsNull": false,
        "Value": 1201,
        "CalcId": 0,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["M", "M"],
        "IsNull": false,
        "Value": 51.599999999999994,
        "CalcId": 0,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["M", "F"],
        "IsNull": false,
        "Value": 62,
        "CalcId": 0,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["M", "all"],
        "IsNull": false,
        "Value": 1202,
        "CalcId": 0,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["H", "M"],
        "IsNull": false,
        "Value": 53.2,
        "CalcId": 0,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["H", "F"],
        "IsNull": false,
        "Value": 64,
        "CalcId": 0,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["H", "all"],
        "IsNull": false,
        "Value": 1203,
        "CalcId": 0,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["L", "M"],
        "IsNull": false,
        "Value": 6,
        "CalcId": 1,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["L", "F"],
        "IsNull": false,
        "Value": 10,
        "CalcId": 1,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["L", "all"],
        "IsNull": false,
        "Value": 3206,
        "CalcId": 1,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["M", "M"],
        "IsNull": false,
        "Value": 10,
        "CalcId": 1,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["M", "F"],
        "IsNull": false,
        "Value": 14,
        "CalcId": 1,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["M", "all"],
        "IsNull": false,
        "Value": 3210,
        "CalcId": 1,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["H", "M"],
        "IsNull": false,
        "Value": 14,
        "CalcId": 1,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["H", "F"],
        "IsNull": false,
        "Value": 18,
        "CalcId": 1,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["H", "all"],
        "IsNull": false,
        "Value": 3214,
        "CalcId": 1,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["L", "M"],
        "IsNull": false,
        "Value": 51.5,
        "CalcId": 2,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["L", "F"],
        "IsNull": false,
        "Value": 62.5,
        "CalcId": 2,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["L", "all"],
        "IsNull": false,
        "Value": 2002.5,
        "CalcId": 2,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["M", "M"],
        "IsNull": false,
        "Value": 54.099999999999994,
        "CalcId": 2,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["M", "F"],
        "IsNull": false,
        "Value": 65.5,
        "CalcId": 2,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["M", "all"],
        "IsNull": false,
        "Value": 2004.5,
        "CalcId": 2,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["H", "M"],
        "IsNull": false,
        "Value": 56.7,
        "CalcId": 2,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["H", "F"],
        "IsNull": false,
        "Value": 68.5,
        "CalcId": 2,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["H", "all"],
        "IsNull": false,
        "Value": 2006.5,
        "CalcId": 2,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["L", "M"],
        "IsNull": false,
        "Value": 75,
        "CalcId": 3,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["L", "F"],
        "IsNull": false,
        "Value": 150,
        "CalcId": 3,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["L", "all"],
        "IsNull": false,
        "Value": 963601.5,
        "CalcId": 3,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["M", "M"],
        "IsNull": false,
        "Value": 129,
        "CalcId": 3,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["M", "F"],
        "IsNull": false,
        "Value": 217,
        "CalcId": 3,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["M", "all"],
        "IsNull": false,
        "Value": 965605,
        "CalcId": 3,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["H", "M"],
        "IsNull": false,
        "Value": 186.2,
        "CalcId": 3,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["H", "F"],
        "IsNull": false,
        "Value": 288,
        "CalcId": 3,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["H", "all"],
        "IsNull": false,
        "Value": 967610.5,
        "CalcId": 3,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["L", "M"],
        "IsNull": false,
        "Value": 1,
        "CalcId": 1200,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["L", "F"],
        "IsNull": false,
        "Value": 1,
        "CalcId": 1200,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["L", "all"],
        "IsNull": false,
        "Value": 1201,
        "CalcId": 1200,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["M", "M"],
        "IsNull": false,
        "Value": 1,
        "CalcId": 1200,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["M", "F"],
        "IsNull": false,
        "Value": 1,
        "CalcId": 1200,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["M", "all"],
        "IsNull": false,
        "Value": 601,
        "CalcId": 1200,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["H", "M"],
        "IsNull": false,
        "Value": 1,
        "CalcId": 1200,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["H", "F"],
        "IsNull": false,
        "Value": 1,
        "CalcId": 1200,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["H", "all"],
        "IsNull": false,
        "Value": 401,
        "CalcId": 1200,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["L", "M"],
        "IsNull": true,
        "Value": 0,
        "CalcId": 1201,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["L", "F"],
        "IsNull": false,
        "Value": 10,
        "CalcId": 1201,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["L", "all"],
        "IsNull": false,
        "Value": 4.0075,
        "CalcId": 1201,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["M", "M"],
        "IsNull": false,
        "Value": 10,
        "CalcId": 1201,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["M", "F"],
        "IsNull": false,
        "Value": 7,
        "CalcId": 1201,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["M", "all"],
        "IsNull": false,
        "Value": 4.007490636704119,
        "CalcId": 1201,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["H", "M"],
        "IsNull": false,
        "Value": 7,
        "CalcId": 1201,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["H", "F"],
        "IsNull": false,
        "Value": 6,
        "CalcId": 1201,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["H", "all"],
        "IsNull": false,
        "Value": 4.007481296758105,
        "CalcId": 1201,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["L", "M"],
        "IsNull": false,
        "Value": 1.03,
        "CalcId": 1202,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["L", "F"],
        "IsNull": false,
        "Value": 1.0245901639344261,
        "CalcId": 1202,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["L", "all"],
        "IsNull": false,
        "Value": 2.5,
        "CalcId": 1202,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["M", "M"],
        "IsNull": false,
        "Value": 1.0285171102661597,
        "CalcId": 1202,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["M", "F"],
        "IsNull": false,
        "Value": 1.0234375,
        "CalcId": 1202,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["M", "all"],
        "IsNull": false,
        "Value": 2.49626400996264,
        "CalcId": 1202,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["H", "M"],
        "IsNull": false,
        "Value": 1.0271739130434783,
        "CalcId": 1202,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["H", "F"],
        "IsNull": false,
        "Value": 1.0223880597014925,
        "CalcId": 1202,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["H", "all"],
        "IsNull": false,
        "Value": 2.4925465838509315,
        "CalcId": 1202,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["L", "M"],
        "IsNull": true,
        "Value": 0,
        "CalcId": 1203,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["L", "F"],
        "IsNull": false,
        "Value": 2.5,
        "CalcId": 1203,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["L", "all"],
        "IsNull": false,
        "Value": 1204.501875,
        "CalcId": 1203,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["M", "M"],
        "IsNull": false,
        "Value": 2.5000000000000004,
        "CalcId": 1203,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["M", "F"],
        "IsNull": false,
        "Value": 1.75,
        "CalcId": 1203,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["M", "all"],
        "IsNull": false,
        "Value": 602.7496878901374,
        "CalcId": 1203,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["H", "M"],
        "IsNull": false,
        "Value": 1.7499999999999998,
        "CalcId": 1203,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["H", "F"],
        "IsNull": false,
        "Value": 1.5,
        "CalcId": 1203,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }, {
        "Dims": ["H", "all"],
        "IsNull": false,
        "Value": 402.1656275976725,
        "CalcId": 1203,
        "RunDigest": "c519fc5869f244ac4c80ae44695a4272"
    }
]
```
