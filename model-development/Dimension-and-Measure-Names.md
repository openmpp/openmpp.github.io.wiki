[Home](home) > [Model Development Topics](Model-Development-Topics) > **Dimension and Measure Names**

This topic describes how to name a parameter dimension, a table dimension, or a table measure in model code.

#### Related topics
* [Model Code](model-code)

#### Topic contents
* [Introduction and example](#introduction-and-example)
* [Name restrictions](#name-restrictions)
* [Restrictions](#restrictions)

### Introduction and example

Each dimension of a parameter or table and each measure of a table has an associated name.  For example the 1-dimensional table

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

has a single dimension named `Dim0` and two measures named `Expr0` and `Expr1`.  These names are used to identify individual cells in the table.  If a run with this table is exported in `.csv` format, an extract of the file `T02_totalPopulationByYear.csv` might look like:

expr_name|dim0|expr_value
---------|----|----------
Expr0|0|5000
Expr0|1|5000
Expr0|2|5000
...||
Expr0|99|5000
Expr0|100|5000
Expr1|0|5000
Expr1|1|5000
Expr1|2|5000
...||

Where `dim0` identifies the cell coordinates and `Expr0` and `Expr1` identify the measure.
The generated default names `Dim0`, `Expr0`, and `Expr1` are non-descriptive.  That can make downstream use of exported results difficult and error-prone.

Descriptive names can be explicitly assigned to the dimension and the measures in the table declaration, as follows:

```cpp
table Person T02_TotalPopulationByYear //EN Life table
{
    //EN Age
    age => integer_age *
    {
        pop => unit,     //EN Population start of year
        py => duration() //EN Average population in year
    }
};
```

The table dimension is now named `age` and the measures are named `pop` and `py`.  The `.csv` file would now look something like this:

expr_name|age|expr_value
---------|----|----------
pop|0|5000
pop|1|5000
pop|2|5000
...||
pop|99|5000
pop|100|5000
py|0|5000
py|1|5000
py|2|5000
...||

Names can also be specified using a comment-based syntax, e.g.

```cpp
//NAME T02_TotalPopulationByYear.Dim0 age
//NAME T02_TotalPopulationByYear.Expr0 pop
//NAME T02_TotalPopulationByYear.Expr1 py
```

[[back to topic contents]](#topic-contents)

### Name restrictions

Dimension and measure names in OpenM++ exported files facilitate direct use in downstream analysis.  For example, a `.csv` could be opened in Excel and used as a pivot table, or imported into R or SAS, with meaningful column names.  There are many methods to do downstream analysis, each with its own restrictions on names.  The following restrictions apply to dimension and measure names in OpenM++ to reduce potential problems in downstream analysis:

* The maximum length of a name is 32 characters.
* Names consist of uppercase A-Z, lowercase a-z, digits 0-9, and the _ character
* Names are unique within the dimensions or measures of a given parameter or table

If a name does not meet these restrictions, the OpenM++ compiler will emit a warning and 'mangle' the name to meet the restrictions, e.g. by replacing forbidden characters by _, by truncating the name, or by appending a trailing numeric suffix to disambiguate identical names.

If Default parameter values are provided using `.csv` files with column names, those names must correspond to those given in the model source code, 'mangled' if that was necessary.

[[back to topic contents]](#topic-contents)

### Restrictions

Content to follow.

[[back to topic contents]](#topic-contents)
