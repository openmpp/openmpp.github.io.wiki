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

### Bag of tricks

Content to follow.

bit packing 
table suppression and table groups 
table margins 
entity packing 
memory report 
time_type 
real_type 
compute rather than store 
use value_out and flash tables
use smaller c types, or range and classification
hook to self-scheduling events, e.g. self_scheduling_int(age)
be economical with events
be encomical with tables (use tables_retain routinely, repeat a run to probe with detailed tables).
use ordinal statistics very sparingly (or not at all)
use a unitary Ticker actor to push common characteristics to the population, e.g. year


[[back to topic contents]](#topic-contents)
