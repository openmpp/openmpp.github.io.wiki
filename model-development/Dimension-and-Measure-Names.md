[Home](home) > [Model Development Topics](Model-Development-Topics) > **Dimension and Measure Names**

This topic describes how to name a parameter dimension, a table dimension, or a table measure in model code.

#### Related topics
* [Model Code](model-code)

#### Topic contents
* [Introduction and example](#introduction-and-example)
* [Syntax](#syntax)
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

has a single dimension `Dim0` and two measures `Expr0` and `Expr1`.  These names are used to identify individual cells in the table.  If a run with this table is exported in `.csv` format, an extract of the file `T02_totalPopulationByYear.csv` might look like:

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
Default names like `Dim0`, `Expr0`, and `Expr1` are non-descriptive, which can make the `.csv` file harder to use. The table dimension and measures can be assigned descriptive names in the table declaration, as follows:

```cpp
table Person T02_TotalPopulationByYear //EN Life table
{
	//EN Age
	age => integer_age *
	{
		popstart => unit, //EN Population start of year
		py => duration()  //EN Average population in year
	}
};
```

Where the dimension has been named `age` and the measures namedc `popstart` and `py`.  With this modified declaration, the `.csv` now looks like this:

expr_name|age|expr_value
---------|----|----------
popstart|0|5000
popstart|1|5000
popstart|2|5000
popstart|3|5000
popstart|4|5000
...||
popstart|99|5000
popstart|100|5000
py|0|5000
py|1|5000
py|2|5000
py|3|5000
py|4|5000
...||

[[back to topic contents]](#topic-contents)


### Syntax

Content to follow.

[[back to topic contents]](#topic-contents)

### Restrictions

Content to follow.

[[back to topic contents]](#topic-contents)
