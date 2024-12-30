[Home](home) > [Model Development Topics](Model-Development-Topics) > **Screened Tables**

Screened tables let model developers implement Statistical Disclosure Control policies at the cell level of entity tables.
Screened tables can also be used to suppress statistically unreliable cells,
or to round values to avoid impressions of spurious accuracy in model outputs.

#### Related topics
* [Entity Tables](Entity-Tables)
* [Model Code](model-code)


#### Topic contents
* [Introduction](#introduction) Introduction
* [Overview](#overview) Overview
* [Syntax and simple example](#syntax-and-simple-example) Syntax and simple example
* [Limitations](#limitations) Limitations
* [Extrema Collections](#extrema-collections) Extrema collections
* [Arguments](#arguments) Arguments of the transformation function
* [Examples](#examples) Examples

### Introduction

content to follow.

Selected References:

* [Statistical disclosure control (Wikipedia)&#8599;](https://en.wikipedia.org/wiki/Statistical_disclosure_control)
* [The SACRO guide to statistical output checking&#8599;](https://zenodo.org/records/10054629)

[[back to topic contents]](#topic-contents)

### Overview

The examples in this topic are based on the model `SM1` in the OpenM++ distribution in `OM_ROOT/models/SM1`.
`SM1` is a simple model which adds several attributes to the `NewCaseBased` model to provide raw material for the examples in this topic.

The example tables in this topic can be pasted into the module `SM1/code/ScreenedTables.ompp`,
and example screening code can be pasted into the body of the function `TransformScreened1` in `SM1/code/ScreeneingCode.ompp`.

[[back to topic contents]](#topic-contents)

### Syntax and simple example

To activate one of the four screening methods for a given entity table,
include exactly one of the four keywords `screened1`, `screened2`, `screened3`, or `screened4` in the table's properties,
and supply a definition for the corresponding C++ transformation function.
For example, the following table is declared in `SM1/code/ScreenedTables.ompp`:

```
table snapshot screened1 Person EarningsAt50
[trigger_entrances(integer_age, 50)]
{
    {
        unit,           //EN Persons
        mean(earnings), //EN Average earnings
        P50(earnings)   //EN Median earnings
    }
};
```

The table property `screened1` specifies that it will be screened using screening method #1,
which uses the C++ transformation function `TransformScreened1`.

That means that each of the three accumulators (statistics) in each cell of `EarningsAt50`
(it has only one cell) will be subject to modification by the developer-supplied C++ function `TransformScreened1`.
This function is called automatically when the simulation of each sub/member/replicate completes,
for each cell (including margin cells if any) and for each accumulator (statistic) of this table
(and of any other tables screened using screening method #1).

The developer-supplied function `TransformScreened1` takes 8 arguments,
whose values are supplied by the framework and which are described in more detail [below](#arguments).
The first argument `in_value` is a value in the table before modification.
The function returns a single value: the possibly modified value.
Here's an example of the function body of `TransformScreened1`
defined in the model code module `SM1/code/ScreeningCode.ompp`:

```cpp
double TransformScreened1(
    const double in_value,
...
)
{
    /// transformed value, initialized to quiet NaN (shows as empty)
    double out_value = UNDEF_VALUE;

    // notional example of transformation (round to 00's)
    
    // scale value down by 100x
    out_value = in_value / 100.0;
    // round to nearest integer
    out_value = std::trunc(out_value + 0.5);
    // scale value up by 100x
    out_value *= 100.0;

    return out_value;
}
```

The C++ code in this example rounds all table values to the nearest 100.
Note that this example code does not perform as expected for negative values.

An unscreened version of this table (without `screened1` in the table declaration),
produces these results:

 value | label
------:|-----
2538   | Persons
99203.9 | Average earnings
101191 | Median earnings

whereas the screened version (with `screened1` in the table declaration as above),
produces these results:

 value | label
------:|-----
2500   | Persons
99200  | Average earnings
101200 | Median earnings

[[back to topic contents]](#topic-contents)

### Limitations

content to follow

[[back to topic contents]](#topic-contents)

### Extrema collections

Screening information includes a pair of 'extrema' collections containing the highest and lowest observations underlying the value being screened.
By default, these collections hold the highest 5 and lowest 5 observations.
The number of observations in these collections can be changed using the 4 `screened_extremas[1-4]_size` options.
For example the following statement causes only the highest 3 and lowest 3 observations to be held in the extrema collections for method #1:

```cpp
options screened1_extremas_size = 3;
```
Reducing the size of the extrema collections reduces memory and processing requirements.

[[back to topic contents]](#topic-contents)

### Arguments

content to follow

[[back to topic contents]](#topic-contents)

### Examples

content to follow.

[[back to topic contents]](#topic-contents)
