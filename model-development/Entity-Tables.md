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

An increment is based on the value of an attribute when an entity enters a table cell and the value when it exits the cell.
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

* [Non-numeric floating point values](#non-numeric-floating-point-values) 
* [Non-numeric values in OpenM++](#non-numeric-values-in-openm) 
* [Increments and accumulators](#increments-and-accumulators) 
* [Invalid table increments](#invalid-table-increments) 

[[back to topic contents]](#topic-contents)

#### Non-numeric floating point values

A floating point number in OpenM++ is a C++ IEEE `double` or `float`, which is supported on most CPU hardware.
It can hold an exact value like `123` or `0.5` or an approximation to a Real number like `0.1` or `pi`.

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
Note: The C++ specification guarantees that overflow occurs if the argument is greater than 709.8. 

Numeric values can sometimes result from floating point operators or function calls using non-numeric values, e.g.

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
Note: The C++ specification states that all operators with NaN return NaN, including _all_ comparison operators.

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
3. Derived parameters of floating point type are initialized to `NaN` (all cells).
4. An attribute of floating point type (`float`, `double`, `real`, or `Time`) can have a non-numeric value, depending on model logic.
5. A `maximum` table accumulator is initialized to `-inf`, and a `minimum` table accumulator to `+inf`.

[[back to increment validity]](#increment-validity)  
[[back to topic contents]](#topic-contents)

#### Increments and accumulators

Each cell of an entity table contains one or more accumulators specified in the expression dimension of the table.
As attributes change value during a run,
[increments](#increments)
are _pushed_ to accumulators of the current cell of the table.
An accumulator might be a running count of increments, the running sum, the current maximum value, or a collection of all pushed values. 
When a run completes, statistics are _extracted_ from the table accumulators for each cell to produce final values for that table cell.
For example, the median `P50` for an attribute in a table cell is extracted from the accumulator underlying `P50`,
which is a collection of all increments pushed to the cell during the run.
The `P50` statistic is computed by sorting the collection and finding the middle value
(or the average of the two middle values if the number of increments in the collection is even).

[[back to increment validity]](#increment-validity)  
[[back to topic contents]](#topic-contents)

#### Invalid table increments

A non-numeric increment can cause an accumulator to become fixed at a non-numeric value.
Specifically,

1. Pushing an increment with value `+inf` or `-inf` to the `sum` or `gini` accumulators nullifies the effect of any previous or subsequent increment to the accumulator. 
2. Pushing an increment with value `NaN` to _any_ accumulator nullifies the effect of any previous or subsequent increments to the accumulator. 


OpenM++ consider that to be an error in table design or model logic, halts the run, and writes a log message like

`Simulation error: Invalid increment -inf in table IncrementTestTable with attribute my_log on or after event MortalityEvent in entity_id 1 in simulation member 0 with combined seed 1 when current time is 48.28895482810955`

If this error occurs, build and run a Debug version of the model with C++ exceptions trapped to suspend execution in the debugger when the error occurs.
This should enable one to identify the model code responsible for the error, because the error is raised immediately when the attribute changes value.
An invalid increment is detected when the increment is pushed to an accumulator.
However, this is less useful in debugging if the root cause was the attribute value when the increment was created.
So, OpenM++ will raise this error if the start value of an increment 

A typical cause is transcendental functions operating on extreme values drawn from a distribution.
Such occurrences might only occur in very large runs, which increase the chances of very rare occurrences.

Normal handling of an invalid table increment can be controlled by the following option:

```cpp
options verify_valid_table_increment = off;  // default is on
```

If this option is `off`, a warning like the following will be written to the log on each run:

`Warning : invalid table increment is not detected with verify_valid_table_increment = off`

A table with an non-numeric cell will display as empty in the UI and in `csv` export.

[[back to increment validity]](#increment-validity)  
[[back to topic contents]](#topic-contents)

### Operators

 Keyword     | Description
-------------|----------------------
interval     | 
event        | 


[[back to topic contents]](#topic-contents)


