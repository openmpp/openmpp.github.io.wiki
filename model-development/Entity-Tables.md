[Home](home) > [Model Development Topics](Model-Development-Topics) > **Entity Tables**

This topic describes entity tables in depth.
This topic is under construction and consists mostly of stub subtopics.

#### Related topics
* [Model Code](model-code)

#### Topic contents
* [Introduction and concepts](#introduction-and-concepts)
* [Flash tables](#flash-tables)
* [Duration tables](#duration-tables)
* [Increments](#increments)
* [Accumulators](#accumulators)
* [Shorthand](#shorthand)
* [Increment Validity](#increment-validity) Increment validity
* [Operators](#operators)

### Introduction and concepts

Content to follow.
Topic outline is incomplete.
The only complete subtopic is 
[Increment Validity](#increment-validity).

[[back to topic contents]](#topic-contents)

### Increments

An increment is based on the value of an attribute when an entity enters a table cell and when it exits the cell.
An entity enters a table cell at simulation entry or when the table filter becomes `true`.
An entity leaves a table cell at simulation exit or when the table filter becomes `false`.
An entity changes cell when attributes used in the classification dimensions of the table change value.


 Keyword     | Description
-------------|----------------------
value_in     | The attribute value when the entity enters the table cell.
value_out    | The attribute value when the entity leaves the table cell.
delta        | The difference in the attribute value between cell exit and cell entrance.
nz_value_in  | The non-zero count of attribute value on entrance.
nz_value_out | The non-zero count of attribute value on exit.
nz_delta     | The non-zero count of the difference in value between exit and entrance.
value_in2    | The square of the value on entrance.
value_out2   | The square of the value on exit.
delta2       | The square of the difference in value between exit and entrance.

[[back to topic contents]](#topic-contents)

### Accumulators

 Keyword | Description
---------|----------------------
unit     |
sum      |
minimum  |
maximum  |
gini     |
P1       |
P2       |
P5       |
P10      |
P20      |
P25      |
P30      |
P40      |
P50      | median
P60      |
P70      |
P75      |
P80      |
P90      |
P95      |
P98      |
P99      |

[[back to topic contents]](#topic-contents)

### Shorthand

These keywords are a more compact way of specifying commonly-used combinations of increments and accumulators.


 Keyword         | Equivalent 
-----------------|----------------------
delta(x)         | sum(delta(x))
delta2(x)        | sum(delta2(x))
nz_delta(x)      | sum(nz_delta(x))
value_in(x)      | sum(value_in(x))
value_in2(x)     | sum(value_in2(x))
nz_value_in(x)   | sum(nz_value_in(x))
value_out(x)     | sum(value_out(x))
value_out2(x)    | sum(value_out2(x))
nz_value_out(x)  | sum(nz_value_out(x))
max_delta(x)     | maximum(delta(x))
max_value_in(x)  | maximum(value_in(x))
max_value_out(x) | maximum(value_out(x))
min_delta(x)     | minimum(delta(x))
min_value_in(x)  | minimum(value_in(x))
min_value_out(x) | minimum(value_out(x))

[[back to topic contents]](#topic-contents)

### Increment Validity

This subtopic contains the following sections:

* [Non-numeric floating point values](#non--numeric-floating-point-values) 
* [Non-numeric values in OpenM++](#2) 
* [Invalid table increments](#invalid-table-increments) 

[[back to topic contents]](#topic-contents)

#### Non-numeric floating point values

A floating point number in OpenM++ is a C++ IEEE `double` or `float`, which is supported on most CPU hardware.
It can hold an exact value like `123` or `0.5` or an approximation to a Real number like as `0.1` or `pi`.

A floating point number can also hold one of three special non-numeric values: `+inf`, `-inf`, or `NaN` (indeterminate).

Non-numeric values arise naturally from arithmetic operators or function calls, e.g.

Expression   | Result
-------------|---------
`1.0 / 0.0`  | `+inf`
`-1.0 / 0.0` | `-inf`
`0.0 / 0.0`  | `NaN`
`log(0.0)`   | `-inf`
`log(-1.0)`  | `NaN`
`sqrt(-1.0)` | `NaN`
`exp(710.0)` | `+inf`

Numeric values can sometimes result from floating point operators or function calls, e.g.

Expression   | Result
-------------|---------
`1.0 / +inf` | `0.0`
`atan(+inf)` | `pi/2`
`exp(-inf)`  | `0.0`

Logical comparison operators work with non-numeric values, e.g.

Expression     | Result
---------------|---------
`+inf > 42.0`  | `true`
`-inf < +inf`  | `true`
`NaN` < `+inf` | `false`
`NaN` == `NaN` | `false`
`NaN` != `NaN` | `false`

Operations involving non-numeric values typically result in non-numeric values, e.g.

Expression    | Result
--------------|---------
`+inf + 1.0`  | `+inf`
`+inf - 1.0`  | `+inf`
`+inf + +inf` | `+inf`
`sqrt(+inf)`  | `+inf`

This is always the case for `NaN`, which propagates in all operations and functions, e.g.

Expression    | Result
--------------|---------
`NaN + 1.0`   | `NaN`
`+inf + NaN`  | `NaN`
`sqrt(NaN)`   | `NaN`

Sometimes operations involving `+inf` or `-inf` can produce `NaN`, e.g.

Expression    | Result
--------------|---------
`+inf - +inf` | `NaN`
`+inf / +inf` | `NaN`
`+inf / 0.0`  | `NaN`

[[back to increment validity]](#increment-validity)  
[[back to topic contents]](#topic-contents)

#### Non-numeric values in OpenM++

Non-numeric values are used in several ways in OpenM++:
1. Global time is initialized to `-inf` before each case or replicate/sub.
2. All event times are initialized to `+inf` before each case or replicate/sub.
3. Derived parameters of floating point type are initialized to `NaN` (each cell if multi-dimensional).
4. An attribute of floating point type (`float`, `double`, `real`, or `Time`) can have a non-numeric value, depending on model logic.
5. A `maximum` table accumulator is initialized to `-inf`, and a `minimum` table accumulator to `+inf`.

[[back to increment validity]](#increment-validity)  
[[back to topic contents]](#topic-contents)

#### Invalid table increments

Each cell of an entity table contains one or more accumulators specified in the expression dimension of the table.
As attributes change value during a run, increments are _pushed_ to accumulators of the current cell of the table.
An accumulator might be the count, the running sum, the current maximum value, or a collection of all pushed values. 
When a run completes, statistics are _extracted_ from the table accumulators for each cell to produce final values for that table cell.
For example, the median value of a cell is extracted from the accumulator for `P50` which consists of a collection of all increments pushed to the cell during the run.

A non-numeric increment can cause an accumulator to become stuck at the non-numeric value,

so that pushing a `NaN` to any accumulator nullifies the effect of any previous or subsequent increments.

Pushing `+inf` or `-inf` to the `sum` accumulator nullifies the effect of any previous or subsequent increments.


[[back to increment validity]](#increment-validity)  
[[back to topic contents]](#topic-contents)

### Operators

 Keyword     | Description
-------------|----------------------
interval     | 
event        | 


[[back to topic contents]](#topic-contents)


