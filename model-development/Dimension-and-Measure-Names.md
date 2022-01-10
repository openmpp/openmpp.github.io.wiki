[Home](home) > [Model Development Topics](Model-Development-Topics) > **Dimension and Measure Names**

This topic describes how to name a parameter dimension, a table dimension, or a table measure in model code.
These names are used in runs expoirted from OpenM++.

#### Related topics
* [Model Code](model-code)

#### Topic contents
* [Introduction and examples](#introduction-and-examples)
* [Name restrictions](#name-restrictions)
* [Heuristic names](#heuristic-names)

### Introduction and examples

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

has a single dimension with *default name* `Dim0` and two measures with default names `Expr0` and `Expr1`.  These names are used to identify individual cells in the table.  If a run with this table is exported in `.csv` format, an extract of the file `T02_totalPopulationByYear.csv` might look like:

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

An *explicit name* can be assigned to dimension and measures in model source code using the naming operator `=>`, in which case it replaces the default name.  The following example replaces teh default names `Dim0`, `Expr1`, and `Expr2` with more descriptive names.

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

The table dimension is now named `age` and the measures are named `pop` and `py`.  The `.csv` file would now look something like:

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

Explicit names can also be specified using a comment-based syntax.  The following lines have the same effect as the preceding example:

```cpp
//NAME T02_TotalPopulationByYear.Dim0 age
//NAME T02_TotalPopulationByYear.Expr0 pop
//NAME T02_TotalPopulationByYear.Expr1 py
```

*Modgen-specific* The naming operator `=>` syntax is not recognized by Modgen and will produce a syntax error.  For x-compatible model code, use the `//NAME` syntax.

[[back to topic contents]](#topic-contents)

### Name restrictions

Dimension and measure names in exported files facilitate direct use in downstream analysis.  For example, a `.csv` could be opened in Excel and used as a pivot table, or imported into R or SAS, with meaningful column names.  There are many ways to do downstream analysis, each with its own name restrictions.  OpenM++ uses the following restrictions to dimension and measure names to reduce potential problems in downstream analysis:

A name  
* has a maximum length of 32 characters
* has characters in uppercase A-Z, lowercase a-z, digits 0-9, and the _ character
* is unique within the dimensions or measures of the parameter or table

If a name does not meet these restrictions, the OpenM++ compiler will emit a warning and 'mangle' the name to meet the restrictions, e.g. by replacing forbidden characters by _, by truncating the name, or by appending a trailing numeric suffix to disambiguate identical names.

If Default values for a parameter are provided using a `.csv` file, any names in the file must correspond to names in the model source code, possibly 'mangled' to meet naming requirements.

[[back to topic contents]](#topic-contents)

### Heuristic names

Content to follow.

[[back to topic contents]](#topic-contents)
