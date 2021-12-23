[Home](home) > [Model Development Topics](Model-Development-Topics) > **Dimension and Measure Names**

This topic describes how to name a parameter dimension, a table dimension, or a table measure in model code.

#### Related topics
* [Model Code](model-code)

#### Topic contents
* [Introduction and example](#introduction-and-example)
* [Syntax](#syntax)
* [Restrictions](#restrictions)

### Introduction and example

Each dimension of a parameter or table and each measure of a table has an associated name.  For example the table

```cpp
table Person T02_TotalPopulationByYear  //EN Life table
{
    //EN Age
    integer_age *		
    {
        unit,        //EN Population start of year
        duration()   //EN Average population in year
    }
};
```

has a single dimension `Dim0` and two measures `Expr0` and `Expr1`.  These names are used to identify individual cells in the table.  If a run with this table is exported in `.csv` format, an extract of the file `T02_totalPopulationByYear.csv` might contain:

expr_name|dim0|expr_value
---------|----|----------
Expr0|0|5000
Expr0|1|5000
Expr0|2|5000
Expr0|3|5000
Expr0|4|5000
...||
Expr0|99|5000
Expr0|100|5000
Expr1|0|5000
Expr1|1|5000
Expr1|2|5000
Expr1|3|5000
Expr1|4|5000
...||

Where `dim0` identifies the cell coordinates and `Expr0` and `Expr1` identify the measure.
Default names like `Dim0`, `Expr0`, and `Expr1` are non-descriptive.

[[back to topic contents]](#topic-contents)


### Syntax

Content to follow.

[[back to topic contents]](#topic-contents)

### Restrictions

Content to follow.

[[back to topic contents]](#topic-contents)
