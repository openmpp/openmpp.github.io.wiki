[Home](home) > [Model Development Topics](Model-Development-Topics) > **Entity Tables**

This topic describes entity tables in depth.
This topic is under construction and consists mostly of stub subtopics.

#### Related topics
* [Model Code](model-code)

#### Topic contents
* [Introduction and concepts](#introduction-and-concepts)
* [Flash tables](#flash-tables)
* [Duration tables](#duration tables)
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
             | 
nz_value_in  | 
nz_value_out | 
nz_delta     | 
             | 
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

[[back to topic contents]](#topic-contents)

### Operators

 Keyword     | Description
-------------|----------------------
interval     | 
event        | 


[[back to topic contents]](#topic-contents)


