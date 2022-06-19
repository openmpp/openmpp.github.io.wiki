[Home](home) > [Model Development Topics](Model-Development-Topics) > **Memory Use**

This topic is a compendium of information about memory use, from the general to the specific.

#### Related topics
* [Model Code](model-code)
* [Model Resource Use](model-resource-use)

#### Topic contents
* [Introduction and Background](#introduction-and-background) 
* [Trade-offs in model architecture](#trade-offs-in-model-architecture) Population size, interactions, and complexity
* [Bag of Tricks](#bag-of-tricks) What it says

### Introduction and Background

Content to follow.

[[back to topic contents]](#topic-contents)

### Trade-offs in model architecture

Content to follow.

[[back to topic contents]](#topic-contents)

### Bag of Tricks

Under construction.

* [Exploit the resource use report](#exploit-the-resource-use-report) Use the report to focus efforts fruitfully
* [Suppress table groups](#suppress-table-groups): Use and suppress table groups
* [Change time type to float](#change-time-type-to-float): Use `time-type` to halve time storage
* [Use value_out with flash tables](#use-value_out-with-flash-tables): Use `value_out` instead of `value_in`, especially with flash tables
* [Enable entity packing](#enable-entity-packing): Enable the `entity_member_packing` option
* [Use mutable real type](#use-mutable-real-type): Use `real` for floating point values
* [Prefer range and classification to int](Prefer-range-and-classification-to-int)
* [Use bit packing collections](#use-bit-packing-collections): Store large arrays of `bool` in entities efficiently
* [Purge available entity list](#purge-available-entity-list): Purge the available list after all entities of a given type have left

table margins 


compute rather than store 
use smaller c types, or range and classification
hook to self-scheduling events, e.g. self_scheduling_int(age)
be economical with events
be economical with tables (use tables_retain routinely, repeat a run to probe with detailed tables).
avoid ordinal statistics
use a unitary Ticker actor to push common characteristics to the population, e.g. year

[[back to topic contents]](#topic-contents)

#### Exploit the resource use report

Content to follow.

[[back to BoT]](#bag-of-tricks)  
[[back to topic contents]](#topic-contents)

#### Suppress table groups

Content to follow.

[[back to BoT]](#bag-of-tricks)  
[[back to topic contents]](#topic-contents)

#### Change time type to float

Under construction.

The `Time` type is ubiquitous in models.  It is used in attributes, events, and internal entity members.  By default, `Time` wraps the C++ type `double`, which is a double-precision floating point number stored in 8 bytes.  The `time_type` statement allows changing the wrapped type to `float`, which is stored in 4 bytes.  This can have a significant effect on memory use.  For example, here is the summary report for the 1 million GMM run used to illustrate the [Model Resource Use](model-resource-use) topic where `time_type` is `double` (the default settings):

```
+---------------------------+
| Resource Use Summary      |
+-------------------+-------+
| Category          |    MB |
+-------------------+-------+
| Entities          |  1924 |
|   Doppelganger    |   552 |
|   Person          |  1372 |
|   Ticker          |     0 |
| Multilinks        |    10 |
| Events            |    80 |
| Sets              |   196 |
| Tables            |     0 |
+-------------------+-------+
| All               |  2213 |
+-------------------+-------+
```

Here is the report for the same 1 million run with `time_type` set to `float`:

```
+---------------------------+
| Resource Use Summary      |
+-------------------+-------+
| Category          |    MB |
+-------------------+-------+
| Entities          |  1654 |
|   Doppelganger    |   515 |
|   Person          |  1138 |
|   Ticker          |     0 |
| Multilinks        |    10 |
| Events            |    80 |
| Sets              |   196 |
| Tables            |     0 |
+-------------------+-------+
| All               |  1943 |
+-------------------+-------+
```

Memory usage of the `Person` entity was 17% smaller.

Discussion of maximum precision of float, e.g. for $ quantities with exact cents to follow.

Discussion of maximum precision of time with float vs. double to follow.

[[back to BoT]](#bag-of-tricks)  
[[back to topic contents]](#topic-contents)

#### Use value_out with flash tables

Content to follow.

[[back to BoT]](#bag-of-tricks)  
[[back to topic contents]](#topic-contents)

#### Enable entity packing

Content to follow.

[[back to BoT]](#bag-of-tricks)  
[[back to topic contents]](#topic-contents)

#### Use mutable real type

Content to follow.

[[back to BoT]](#bag-of-tricks)  
[[back to topic contents]](#topic-contents)

#### Prefer range and classification to int

Content to follow.

[[back to BoT]](#bag-of-tricks)  
[[back to topic contents]](#topic-contents)

#### Use bit packing collections

Content to follow.

[[back to BoT]](#bag-of-tricks)  
[[back to topic contents]](#topic-contents)

#### Purge available entity list

Content to follow.

[[back to BoT]](#bag-of-tricks)  
[[back to topic contents]](#topic-contents)

