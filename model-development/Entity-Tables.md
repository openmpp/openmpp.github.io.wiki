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

 Keyword     | Description
-------------|----------------------
value_in     | 
value_out    | 
delta        | 
&nbsp;       | 
nz_value_in  | 
nz_value_out | 
nz_delta     | 
&nbsp;       | 
value_in2    | 
value_out2   | 
delta2       | 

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

A attribute of floating point type (`float`, `double`, `real`, or `Time`) can contain a non-numeric value (also known as a `special value` in C++).
Non-numeric values are `+inf`, `-inf`, and `NaN` (indeterminate).

Non-numeric values arise naturally from floating-point operators or function calls, e.g.

Expression   | Result
-------------|---------
`1.0 / 0.0`  | `+inf`
`-1.0 / 0.0` | `-inf`
`0.0 / 0.0`  | `NaN`
`log(0.0)`   | `-inf`
`sqrt(-1.0)` | `NaN`

Numeric values can sometimes result from floating point operators or function calls, e.g.

Expression   | Result
-------------|---------
`1.0 / +inf` | `0.0`
`atan(+inf)  | `pi/2`
`exp(-inf)   | `0.0`

Sometimes operations involving `+inf` or `-inf` can produce `NaN`, e.g.

Expression   | Result
-------------|---------
`+inf - +inf | `NaN`
`+inf/+inf`  | `NaN`
`exp(-inf)   | `0.0`




For example, the standard function `log(0.0)` returns the value `-inf`, and the value of `0.0 / 0.0` returns `NaN`.

A non-numeric increment can compromise an accumulator.
For example, if an increment with value `+inf` is pushed to the `sum` accumulator, information on all previous or subsequent increments will be lost, because adding a number fo `+inf` gives `+inf`.



[[back to topic contents]](#topic-contents)

### Operators

 Keyword     | Description
-------------|----------------------
interval     | 
event        | 


[[back to topic contents]](#topic-contents)


