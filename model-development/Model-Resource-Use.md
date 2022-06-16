[Home](home) > [Model Development Topics](Model-Development-Topics) > **Model Resource Use**

This topic describes now to activate and interpret information about model run-time resource use.

#### Related topics
* [Model Code](model-code)

#### Topic contents
* [Introduction and Background](#introduction-and-background) 
* [Syntax and Use](#syntax-and-use) How to activate and use
* [Report Overview](#report-overview) Report overview

### Introduction and Background

OpenM++ models can be demanding applications for processing and memory use.  The `resource_use` option collects and reports information which model developers can use to help identify where resource use is high.  The reports can also sometimes identify model anomalies through unusually high (or low) resource use.  For example, a model developer can use the reports to identify an event which is expected to occur but never does, or an an event with an anomalously high event frequency per entity.

Memory use of a multilink, entity table, set, or event is partly within entities in data members and partly outside entities. The resource usage reports often reflect that distinction.

#### Entities

An entity of a given type such as a `Person` in the RiskPaths model consists of a block of memory of which holds the values of its attributes and other data members.  Each type of entity has a fixed size.  For efficincy, entities which leave the simulation are placed in a pool for potehntial reuse.  As a result, the number of activated (entities which enter the simulation) can be larger than the number of entities allocated (consuming memory).

#### Multilink

A multilink is an attribute of an entity, but the linked entities in that multilink are stored outside the entity.  The number of entities in a multilink is variable.  The current value of an operation on a multilink (such as `sum_over`) is held in an attribute of the entity.

#### Entity table

The cells of an entity table are in memory outside of entities.  Each cell contains accumulators to which entity contributions (increments) are pushed during the simulation.  Each entity also contains an `Increment` member which manages the entity's current contribution to the table.  Additional members in the entity may be assoicated with a table. Examples are an identity attribute for the table filter, the lagged value of an attribute, or the value of an attribute at the start of the current table increment.  An entity table can also contain, for each cell, one or more collections of microdata used for the subsequent calculation of ordinal statistics (e.g. median, Gini coefficient, percentiles).

#### Set

The cells of an entity set are in memory outside of entities.  Each cell of a set contains a collection of entities which satisfy the conditions to be in the cell.  The entity contains a data member which contains the index of the entity in the set.  The entity might also contain an attribute for the filter of the entity set. 

#### Event

Each event has an `Event` data member in the entity of the event.  Pointers to these events are held in an event queue. The event queue of a time-based (interacting population) model can be large because each event of each entity is in the queue. A next occurence time of an event is recalculated when, as a result of an event, the attributes used in the calculation of the event time change.  Not all events are in the event queue.  An event with next occurrence time of infinity is not in the queue, as are events whose future time is explicitly right-censored by model logic and the `censor_event_time` option.  This improves efficiency by eliminating queue operations with no effect and reducing the total size of the queue. Maintaining the event queue can be computationally intensive, and account for a significant fraction of model run time.  The computational cost of evcent queue maintenance depends on the number of queue operations and the size of the queue.

[[back to topic contents]](#topic-contents)

### Syntax and Use

By default, gathering and reporting of runtime information is disabled.  To activate it, include the statement

```cpp
options resource_use = on;
```
in the source code of a model.  A natural place to insert this statement is the module `ompp_framework.ompp`.

This option is intended for model developers, not end users or analysts.  With the option on, there might be a slight reduction in  run performance.  Perhaps more importantly, a voluminous report is written to the run log file for sub/replicate/member 0.

If enabled, the model will write the following warning to the log on every model run:

```
Warning : possible performance impact - model built with resource_use = on
```

It is advisable to run with a single sub when using `resource_use`.
The resource report is written to the run log of the model, and is produced only for sub/replicate/member 0.  If the run has mutliple subs and they run concurrently (via multithreading or multiprocessing) the run log file may contain interleaved lines from different subs, which could break the report into disjointed pieces in the run log.

[[back to topic contents]](#topic-contents)

### Report Overview

The resource use report consists of tables.
The first table gives a high-level breakdown of memory use.  This is followed by detailed resource use by each type of entity (up to 6 such tables for each type of entity).  A final table reports on memory use in derived tables.



[[back to topic contents]](#topic-contents)

