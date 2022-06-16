[Home](home) > [Model Development Topics](Model-Development-Topics) > **Model Resource Use**

This topic describes now to activate and interpret information about model run-time resource use.

#### Related topics
* [Model Code](model-code)

#### Topic contents
* [Introduction and Background](#introduction-and-background) 
* [Syntax and Use](#syntax-and-use) How to activate and use
* [Report Reference](#report-reference) Detail on the components of the resource report

### Introduction and Background

OpenM++ models can be demanding applications for processing and memory use.  The `resource_use` option collects and reports information which model developers can use to help identify where resource use is high.  The reports can also sometimes identify model anomalies through unusually high (or low) resource use.  For example, a model developer can use the reports to identify an event which is expected to occur but never does, or an an event with an anomalously high event frequency per entity.

The following subsections provide background on entities, multilinks, entity tables, sets, and events which may be helpful in understanding resource use reports.

#### Entities

An entity of a given type such as a `Person` in the RiskPaths model consists of a block of memory which holds the values of attributes and other data members.  Each type of entity has a fixed size.  For efficincy, entities which leave the simulation are placed in a pool for potential reuse.  As a result, the number of activated entities (entities which enter the simulation) can be larger than the number of allocated entities  (entity objects consuming memory).

#### Multilink

A multilink is an attribute of an entity, but the linked entities in that multilink are stored outside the entity.  The number of entities in a multilink is variable.  The current value of an operation on a multilink (such as `sum_over`) is held in an attribute of the entity.

#### Entity table

The cells of an entity table are in memory outside of entities.  Each cell contains accumulators to which entity increments are pushed during the simulation.  Each entity contains an `Increment` member for each table which manages the entity's current contribution to the table.  Additional members in the entity may be associated with a table. Examples are an identity attribute for the table filter, the lagged value of an attribute, the value of an attribute at the start of the current table increment.  An entity table can also contain, for each cell, one or more collections of microdata used to calculate ordinal statistics such as median, Gini coefficient, and percentiles.

#### Set

The cells of an entity set are in memory outside of entities.  Each cell of a set contains a collection of entities which satisfy the conditions to be in the cell.  The entity contains a data member for the index of the entity in each set.  If the entity set has a filter, the entity will contain an attribute for it. 

#### Event

Each event has an `Event` data member in the entity of the event.  Pointers to these events are held in an event queue. The event queue of a time-based (interacting population) model can be large because each event of each entity is in the queue. A next occurrence time of an event is recalculated when, as a result of an event, the attributes used in the calculation of the event time change.  Not all events are in the event queue.  An event with next occurrence time of infinity is not in the queue, as are events whose future time is explicitly right-censored by model logic using the `censor_event_time` option.  Maintaining the event queue can be computationally intensive and account for a significant fraction of model run time.  The computational cost of event queue maintenance depends on the number of queue operations and the size of the queue.

[[back to topic contents]](#topic-contents)

### Syntax and Use

By default, gathering and reporting of runtime information is disabled.  To activate it, include the statement

```cpp
options resource_use = on;
```
in the source code of a model.  A natural place to insert this statement is the module `ompp_framework.ompp`.

The resource use report is produced only for sub/replicate/member 0.
It is written to the run log when the sub completes.

It is recommended to run with a single sub when using `resource_use`.
 If the run has multiple subs and they run concurrently the run log file may contain interleaved lines from multiple subs, which could fragment the resource report in the run log.

The `resource_use` option is intended for model development, not model use.  With the option on, there might be a slight reduction in  run performance and a voluminous report is written to the run log.

If `resource_use`  is enabled, the model will write a warning like the following to the log on every model run:

```
Warning : Model built with resource_use = on
```

[[back to topic contents]](#topic-contents)

### Report Reference

This subtopic contains the following sections, each describing a table in the resource use report.

* [General](#general): General information about the report
* [Resource use summary](#resource-use-summary): MB of memory broken out by major categories
* [Entity instances](#entity-instances): Table 1/7 - entity counts and MB
* [Entity members](#entity-members): Table 2/7 - counts of members of the entity
* [Entity multilink elements](#entity-multilink-elements): Table 3/7 - size of multilinks and MB of the entity
* [Entity events](#entity-events): Table 4/7 - event frequencies and presence in the event queue for the entity
* [Entity sets](#entity-sets): Table 5/7 - sets of the entity
* [Entity tables](#entity-tables): Table 6/7 - tables of the entity
* [Entity member detail](#entity-member-detail): Table 7/7 - Information on all members of the entity
* [Derived tables](#serived-tables): Size and MB of derived tables

[[back to topic contents]](#topic-contents)

#### General

The resource use report consists of a series of sections with one or more tables in each section.  Headers in the report demarcate the sections, e.g.

```
************************************
*  Resource Use Detail for Person  *
************************************
```

The first section contains a single table with a high-level summary of memory use.  This is followed by a section on resource use for each kind of entity in the model, e.g. `Person`.  These entity type sections can contain up to 7 tables on resource use for each kind of entity.  The final section reports on memory use of derived tables.

Numbers in the MB column are estimates.  Actual memory use depends on implementation details of the C++ standard library and the host operating system.

Each line of the resource report has a timestamp prefix, as do all lines in run logs.  These prefixes have been stripped in example outputs which follow.

For brevity, "run" below means "sub/replicate/member 0 of the run".  If the run consists of a single sub as recommended above, the two are the same.

The resource use examples below come from different runs of different models so cannot be compared to each other.

[[back to report reference]](#report-reference)  
[[back to topic contents]](#topic-contents)

#### Resource use summary

Here's an example of the Resource Use Summary report.

```
+---------------------------+
| Resource Use Summary      |
+-------------------+-------+
| Category          |    MB |
+-------------------+-------+
| Entities          |    55 |
|   Person          |    16 |
|   Ticker          |     0 |
|   Virus           |    39 |
| Multilinks        |     1 |
| Events            |     2 |
| Sets              |     8 |
| Tables            |     0 |
+-------------------+-------+
| All               |    68 |
+-------------------+-------+
```

The lines for entities report memory use of all allocated entities in the run.  Subsequent lines report memory use outside of entities.  This table contains no information not found in detailed resource use tables.

[[back to report reference]](#report-reference)  
[[back to topic contents]](#topic-contents)

#### Entity instances

Here's an example of the Entity Instances table, which is table 1 of 7 in the Resource Use Detail section for the entity type.

```
+-------------------------------------+
|     Person Instances                |
+--------------+--------------+-------+
| Activations  | Allocations  |    MB |
+--------------+--------------+-------+
|        94831 |        25042 |    16 |
+--------------+--------------+-------+
```

The Activations column is the number of times a `Person` entity entered the simulation.  In this example it is about 4x more than the number of Allocations, which is the number of `Person` entities in memory.  This is reasonable for this time-based model which simulates 3-4 generations.  When a `Person` dies and leaves the simulation the `Person` is placed into a pool and recycled when a new `Person` is born during the simulation.

The MB column is the product of Allocations and the size in bytes of a `Person` entity.

[[back to report reference]](#report-reference)  
[[back to topic contents]](#topic-contents)

#### Entity members

Here's an example of the Entity Members table, which is table 2 of 7 in the Resource Use Detail section for the entity type.

```
+---------------------------+
|     Person Members        |
+-------------------+-------+
| Member            | Count |
+-------------------+-------+
| Attributes        |   103 |
|   Built-in        |     6 |
|   Simple          |    25 |
|   Maintained      |    71 |
|   Link            |     1 |
| Events            |     5 |
| Increments        |     6 |
| Multilink         |     1 |
| Internal          |    52 |
| Array             |     1 |
| Foreign           |     0 |
+-------------------+-------+
| All               |   168 |
+-------------------+-------+
```

[[back to report reference]](#report-reference)  
[[back to topic contents]](#topic-contents)

#### Entity multilinks

Here's an example of the Entity Sets table, which is table 3 of 7 in the Resource Use Detail section for the entity type.

```
```

Verbiage.

[[back to report reference]](#report-reference)  
[[back to topic contents]](#topic-contents)

#### Entity events

Here's an example of the Entity Events table, which is table 4 of 7 in the Resource Use Detail section for the entity type.

```
```

Verbiage.

[[back to report reference]](#report-reference)  
[[back to topic contents]](#topic-contents)

#### Entity sets

Here's an example of the Entity Sets table, which is table 5 of 7 in the Resource Use Detail section for the entity type.

```
```

Verbiage.

[[back to report reference]](#report-reference)  
[[back to topic contents]](#topic-contents)

#### Entity tables

Here's an example of the Entity Tables reource use table, which is table 6 of 7 in the Resource Use Detail section for the entity type.

```
```

Verbiage.

[[back to report reference]](#report-reference)  
[[back to topic contents]](#topic-contents)

#### Entity member detail

Here's an example of the Entity Member detail table, which is table 7 of 7 in the Resource Use Detail section for the entity type.

```
```

Verbiage.

[[back to report reference]](#report-reference)  
[[back to topic contents]](#topic-contents)

#### Derived tables

Here's an example of the Derived Tables resource use table.

```
```

Verbiage.

[[back to report reference]](#report-reference)  
[[back to topic contents]](#topic-contents)



