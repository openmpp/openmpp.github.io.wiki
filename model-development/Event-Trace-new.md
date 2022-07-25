[Home](home) > [Model Development Topics](Model-Development-Topics) > **Event Trace**

This topic describes a model developer feature which reports the evolution of individual entities during a simulation.
 
#### Related topics
* [Model Code](model-code)
* [Test Models](test-models)

#### Topic contents
* [Introduction and outline](#introduction-and-outline) 
* [Quick start](#quick-start) How to build and run a model with event trace capability
* [Worked example 1](#worked-example-1) Filter illustrations
* [Worked example 2](#worked-example-2) Tracing attributes
* [Worked example 3](#worked-example-3) Tracing links and multilinks
* [General information](#general-information) General information
* [Event trace style](#event-trace-style) The `modgen` and `readable` report styles
* [Event trace columns](#event-trace-columns) The seven columns of event trace output
* [Event trace messages](#event-trace-messages) The different kinds of messages in event trace output
* [Event trace options](#event-trace-options) Reference to all event trace options
* [Trace file options](#trace-file-options) Run options to specify trace file name, etc.
* [Trace file API](#trace-file-api) How to toggle trace output from model code

### Introduction and outline

Event trace functionality allows a model developer to probe the simulation of individual entities or groups of entities in detail.
This can help to understand a model, to verify that it is working as intended, and to probe anomalies.

[Quick Start](#quick-start) shows how to build a model with event trace capability and how to enable that capability in a model run.

The quick start is continued in a [worked example](#worked-example) which illustrates how to use `EventTrace` options to probe results.  All available options are described and illustrated.

Event trace output uses the trace file, a file which can be used for text-based model output.  For convenience, options which enable and control the trace file are reprduced in the subtopic [Trace file control options](#trace-file-control-options).

The subtopic [Toggle event trace globally in model code](#control-event-trace-in-model-code) describes an API which enables fine code-based control on event trace output from model code.
This can sometimes be useful to filter event trace output in situations where event trace  filtering capability is insufficient.

[[back to topic contents]](#topic-contents)

### Quick start

This quick start example uses the `RiskPaths` model in `OM_ROOT/models/RiskPaths` in the OpenM++ distribution. 
By default a model is not built with event trace functionality, and without the functionality enabled the examples in this topic will not work.

The subtopic contains the following sections.

* [1. Build model with event trace capability](#1-build-model-with-event-trace-capability) 
* [2. Create model `ini` file with event trace options](#2-create-model-ini-file-with-event-trace-options) 
* [3. Run with default report style](#3-run-with-default-report-style) 
* [4. Run with readable report style](#4-run-with-readable-report-style) 
* [5. Run with all EventTrace options](#5-run-with-all-eventtrace-options) 

[[continue to worked example]](#worked-example)  
[[back to topic contents]](#topic-contents)

#### 1. Build model with event trace capability

Edit the model source code file `RiskPaths/code/TraceOptions.mpp` to change the `event_trace` option from `off` to `on`:

```
options event_trace = on;
```

Build the Release version of RiskPaths.  
In Windows, the model executable will be `RiskPaths/ompp/bin/RiskPaths.exe`.  
In Linux, the model executable will be `RiskPaths/ompp-linux/bin/RiskPaths`.  

[[back to quick start]](#quick-start)  
[[back to topic contents]](#topic-contents)

#### 2. Create model `ini` file with event trace options

In the same folder as the RiskPaths executable, create a file named `Example.ini` with the following content:

```
[OpenM]
TraceToFile = true

[Parameter]
SimulationCases = 5

[EventTrace]
ReportStyle = readable
```


[[back to quick start]](#quick-start)  
[[back to topic contents]](#topic-contents)

#### 3. Run with default report style

From a command prompt, change the current directory to the directory of the RiskPaths executable, then run the model using the `ini` file created in the previous step:
```
RiskPaths -ini Example.ini
```

In Windows you can run the Release version of RiskPaths from inside Visual Studio with the following settings:  
`Solution Configurations` to `Release`  
`Solution Platforms` to `x64`   
`Project Properties > Configuration Properties > Debugging > Command Arguments` to `-ini Example.ini`  
`Project Properties > Configuration Properties > Debugging > Working Directory` to `$(TargetDir)`  
Then to run the model, do  
`Debug > Start without debugging` or Press `Ctrl-F5`.

After the model runs the trace file `RiskPaths.trace.txt` should be present in the same directory as the executable.  It looks like this:

```
         Time   Entity        Age       Id Trace               Value Name                     Remarks
         -inf   Person   0.000000        1 ENTER          ========== ==========               initial time=0.000000,age=0.000000
    24.260999   Person  24.260999        1   EVENT                   Union1FormationEvent
    26.537813   Person  26.537813        1   EVENT                   FirstPregEvent      
    27.260999   Person  27.260999        1   EVENT                   UnionPeriod2Event   
   100.000000   Person 100.000000        1   EVENT                   DeathEvent          
   100.000000   Person 100.000000        1 EXIT           ========== ==========          
         -inf   Person   0.000000        2 ENTER          ========== ==========               initial time=0.000000,age=0.000000
    22.052373   Person  22.052373        2   EVENT                   Union1FormationEvent
    24.678078   Person  24.678078        2   EVENT                   FirstPregEvent      
    25.052373   Person  25.052373        2   EVENT                   UnionPeriod2Event   
   100.000000   Person 100.000000        2   EVENT                   DeathEvent          
   100.000000   Person 100.000000        2 EXIT           ========== ==========          
         -inf   Person   0.000000        3 ENTER          ========== ==========               initial time=0.000000,age=0.000000
    17.050111   Person  17.050111        3   EVENT                   Union1FormationEvent
    20.024665   Person  20.024665        3   EVENT                   FirstPregEvent      
    20.050111   Person  20.050111        3   EVENT                   UnionPeriod2Event   
   100.000000   Person 100.000000        3   EVENT                   DeathEvent          
   100.000000   Person 100.000000        3 EXIT           ========== ==========          
         -inf   Person   0.000000        4 ENTER          ========== ==========               initial time=0.000000,age=0.000000
    17.410717   Person  17.410717        4   EVENT                   FirstPregEvent      
   100.000000   Person 100.000000        4   EVENT                   DeathEvent          
   100.000000   Person 100.000000        4 EXIT           ========== ==========          
         -inf   Person   0.000000        5 ENTER          ========== ==========               initial time=0.000000,age=0.000000
    24.157739   Person  24.157739        5   EVENT                   FirstPregEvent      
   100.000000   Person 100.000000        5   EVENT                   DeathEvent          
   100.000000   Person 100.000000        5 EXIT           ========== ==========          
```

[[back to quick start]](#quick-start)  
[[back to topic contents]](#topic-contents)

#### 4. Run with readable report style

Add a new section `[EventTrace]` to `Example.ini` as follows:

```
[OpenM]
TraceToFile = true

[Parameter]
SimulationCases = 5

[EventTrace]
ReportStyle = readable
```

Re-run RiskPaths specifying turning on the `OpenM.IniAnyKey` option:
```
RiskPaths -ini Example.ini -OpenM.IniAnyKey true 
```

If running in Windows from inside Visual Studio, change 
`Project Properties > Configuration Properties > Debugging > Command Arguments` to `-ini Example.ini -OpenM.IniAnyKey true`  


The trace file `RiskPaths.trace.txt` should now look like this:
```
         -inf  ENTER SIMULATION 00000001 Person.enter_simulation (initial time=0.000000)
         -inf          1.000000 00000001     Person.self_scheduling_int(age)
         -inf         15.000000 00000001     Person.self_scheduling_split(age,AGEINT_STATE)
         -inf         15.000000 00000001     Person.self_scheduling_split(age,AGE_FERTILEYEARS)
         -inf               inf 00000001     Person.self_scheduling_split(active_spell_duration(in_union,true),UNION_DURATION)
         -inf               inf 00000001     Person.self_scheduling_split(active_spell_duration(union_status,US_AFTER_FIRST_UNION),DISSOLUTION_DURATION)
         -inf               inf 00000001     Person.trigger_entrances(parity_status,PS_PREGNANT)
         -inf        100.000000 00000001     Person.timeDeathEvent
         -inf               inf 00000001     Person.timeFirstPregEvent
         -inf               inf 00000001     Person.timeUnion1DissolutionEvent
         -inf               inf 00000001     Person.timeUnion1FormationEvent
         -inf               inf 00000001     Person.timeUnion2DissolutionEvent
         -inf               inf 00000001     Person.timeUnion2FormationEvent
         -inf               inf 00000001     Person.timeUnionPeriod2Event
     1.000000   EVENT(SS) ***** 00000001 Person.self_scheduling_int(age) (age=1.000000)
     1.000000          2.000000 00000001     Person.self_scheduling_int(age)
     1.000000        100.000000 00000001     Person.timeDeathEvent
     2.000000   EVENT(SS) ***** 00000001 Person.self_scheduling_int(age) (age=2.000000)
     2.000000          3.000000 00000001     Person.self_scheduling_int(age)
     2.000000        100.000000 00000001     Person.timeDeathEvent
...
```

The `readable` report style has 4 columns formatted for readability and for scanning voluminous output.

* Column 1 is the global time, which increases continuously (within each case, if a case-based model).
* Column 2 is  either a calculated future time, or text indicating that the line is an event occurence or entity entry/exit.  It is left indented and padded on the right with `*` to stand out from other lines.
* Column 3 is the `entity_id` for the line.  It is left-padded with `0` to align the column visually as a unit.
* Column 4 is the name of the event and entity age in parentheses for event occurrence, or time in parentheses for entity entry/exit.

[[back to quick start]](#quick-start)  
[[back to topic contents]](#topic-contents)

#### 5. Run with all EventTrace options

Modify the EventTrace section of `Example.ini` as follows

```
[OpenM]
TraceToFile = true

[Parameter]
SimulationCases = 5

[EventTrace]
ReportStyle = readable
MaximumLines = 20000
ShowEnterSimulation = no
ShowExitSimulation = no
ShowSelfSchedulingEvents = no
ShowQueuedEvents = no
ShowQueuedSelfSchedulingEvents = no
MinimumTime = -inf
MaximumTime = inf
SelectedEntities = 
SelectedEvents = 
```
 and re-run the model.
 The trace file `RiskPaths.trace.txt` now looks like this:

```
    24.260999   EVENT ********* 00000001 Person.Union1FormationEvent (age=24.260999)
    26.537813   EVENT ********* 00000001 Person.FirstPregEvent (age=26.537813)
    27.260999   EVENT ********* 00000001 Person.UnionPeriod2Event (age=27.260999)
   100.000000   EVENT ********* 00000001 Person.DeathEvent (age=100.000000)
    22.052373   EVENT ********* 00000002 Person.Union1FormationEvent (age=22.052373)
    24.678078   EVENT ********* 00000002 Person.FirstPregEvent (age=24.678078)
    25.052373   EVENT ********* 00000002 Person.UnionPeriod2Event (age=25.052373)
   100.000000   EVENT ********* 00000002 Person.DeathEvent (age=100.000000)
    17.050111   EVENT ********* 00000003 Person.Union1FormationEvent (age=17.050111)
    20.024665   EVENT ********* 00000003 Person.FirstPregEvent (age=20.024665)
    20.050111   EVENT ********* 00000003 Person.UnionPeriod2Event (age=20.050111)
   100.000000   EVENT ********* 00000003 Person.DeathEvent (age=100.000000)
    17.410717   EVENT ********* 00000004 Person.FirstPregEvent (age=17.410717)
   100.000000   EVENT ********* 00000004 Person.DeathEvent (age=100.000000)
    24.157739   EVENT ********* 00000005 Person.FirstPregEvent (age=24.157739)
   100.000000   EVENT ********* 00000005 Person.DeathEvent (age=100.000000)
```

These settings display all model events in all entities in the run, except for self-scheduling events.
Queued times of future events are not displayed.

[[back to quick start]](#quick-start)  
[[back to topic contents]](#topic-contents)

### Worked example

This section continues the [quick start](#quick-start) example to explore using EventTrace filters to find and probe entities in the simulation.

This subtopic contains the following sections:

* [6. Find entities with a specific event](#6-find-entities-with-a-specific-event) 
* [7. Report on specific entities](#7-report-on-specific-entities) 
* [8. Report the complete history of a given entity](#8-report-the-complete-history-of-a-given-entity) 
* [9. Probe a time window](#9-probe-a-time-window) 

[[back to topic contents]](#topic-contents)

#### 6. Find entities with a specific event

RiskPaths simulates how first and second unions affects first birth frequency.  To probe entities which experience a second union, change `SelectedEvents` to only show the `Union2FormationEvent` event:

```
[OpenM]
TraceToFile = true

[Parameter]
SimulationCases = 5

[EventTrace]
ReportStyle = readable
MaximumLines = 20000
ShowEnterSimulation = no
ShowExitSimulation = no
ShowSelfSchedulingEvents = no
ShowQueuedEvents = no
ShowQueuedSelfSchedulingEvents = no
MinimumTime = -inf
MaximumTime = inf
SelectedEntities = 
SelectedEvents = Union2FormationEvent
``` 

The trace file `RiskPaths.trace.txt` now looks like this:

```
```

That's right, it's empty.  That's because the run had only 5 cases and in those 5 cases the `Union2FormationEvent` never occurred.
Expand the run to 10,000 cases by changing `SimulationCases` and set `MaximumLines` to report only the first 10.

```
[OpenM]
TraceToFile = true

[Parameter]
SimulationCases = 10000

[EventTrace]
ReportStyle = readable
MaximumLines = 10
ShowEnterSimulation = no
ShowExitSimulation = no
ShowSelfSchedulingEvents = no
ShowQueuedEvents = no
ShowQueuedSelfSchedulingEvents = no
MinimumTime = -inf
MaximumTime = inf
SelectedEntities = 
SelectedEvents = Union2FormationEvent
```

and run again. The trace file looks like this:

```
    85.748654   EVENT ********* 00000011 Person.Union2FormationEvent (age=85.748654)
    46.987741   EVENT ********* 00000013 Person.Union2FormationEvent (age=46.987741)
    24.942941   EVENT ********* 00000065 Person.Union2FormationEvent (age=24.942941)
    26.208783   EVENT ********* 00000094 Person.Union2FormationEvent (age=26.208783)
    67.733676   EVENT ********* 00000101 Person.Union2FormationEvent (age=67.733676)
    36.152105   EVENT ********* 00000135 Person.Union2FormationEvent (age=36.152105)
    22.466353   EVENT ********* 00000211 Person.Union2FormationEvent (age=22.466353)
    20.010964   EVENT ********* 00000222 Person.Union2FormationEvent (age=20.010964)
    60.116048   EVENT ********* 00000262 Person.Union2FormationEvent (age=60.116048)
    87.325967   EVENT ********* 00000266 Person.Union2FormationEvent (age=87.325967)
Maximum lines exceeded, increase using EventTrace.MaximumLines
```

[[back to worked example]](#worked-example)  
[[back to topic contents]](#topic-contents)


#### 7. Report on specific entities

In the previous step, the `entity_id` of the youngest of the 10 is 222 and the oldest is 266.  To probe those two entities in more detail, set `MaximumLines` to 1000, set `SelectedEvents` to empty to report on all events, and set `SelectedEntities` to report only on those two entities.  Also, set `SimulationCases` to 500 to increase run speed (RiskPaths has only one entity in each case, so this is sufficient to simulate the two cases we're after).

```
[OpenM]
TraceToFile = true

[Parameter]
SimulationCases = 500

[EventTrace]
ReportStyle = readable
MaximumLines = 10000
ShowEnterSimulation = no
ShowExitSimulation = no
ShowSelfSchedulingEvents = no
ShowQueuedEvents = no
ShowQueuedSelfSchedulingEvents = no
MinimumTime = -inf
MaximumTime = inf
SelectedEntities = 222,266
SelectedEvents = 
```

Re-run RiskPaths. The trace file now looks like this:

```
    18.198452   EVENT ********* 00000222 Person.Union1FormationEvent (age=18.198452)
    19.944885   EVENT ********* 00000222 Person.Union1DissolutionEvent (age=19.944885)
    20.010964   EVENT ********* 00000222 Person.Union2FormationEvent (age=20.010964)
    20.212818   EVENT ********* 00000222 Person.FirstPregEvent (age=20.212818)
    21.198452   EVENT ********* 00000222 Person.UnionPeriod2Event (age=21.198452)
   100.000000   EVENT ********* 00000222 Person.DeathEvent (age=100.000000)
    39.395331   EVENT ********* 00000266 Person.Union1FormationEvent (age=39.395331)
    42.395331   EVENT ********* 00000266 Person.UnionPeriod2Event (age=42.395331)
    65.159506   EVENT ********* 00000266 Person.Union1DissolutionEvent (age=65.159506)
    87.325967   EVENT ********* 00000266 Person.Union2FormationEvent (age=87.325967)
   100.000000   EVENT ********* 00000266 Person.DeathEvent (age=100.000000)
```

The evolution of `entity_id` 222 looks a bit odd.  RiskPaths documents `UnionPeriod2Event` as a 3-year period after first union formation which can affect fertility:

```cpp
/*NOTE(Person.UnionPeriod2Event, EN)
	Clock event which changes the union duration state union_status from
	US_FIRST_UNION_PERIOD1 to US_FIRST_UNION_PERIOD2. This event occurs 
	after 3 years in 1st union. The clock is set at first union formation.
*/
```

The event trace shows that for `entity_id` 222 a second union occurred at time=20.010964 and `UnionPeriod2Event` occurred later at time=21.198452 (exactly 3 years after the `Union1FormationEvent` event).  It would be incoherent for `union_status`, which affects fertility, to change 3 years after the start of a first union if the Person is already in a second union.  It might be good to investigate the model logic to confirm that the `UnionPeriod2Event` event has no effect if a second union has already formed.

[[back to worked example]](#worked-example)  
[[back to topic contents]](#topic-contents)

#### 8. Report the complete history of a given entity

Probe `entity_id` 222 in more detail by setting `SelectedEntities` to 222 and observing future event times by turning on `ShowQueuedEvents`:.  All model events except for `DeathEvent` are listed in `SelectedEvents` to remove lines for `DeathEvent` from the report.  Otherwise, the report would be cluttered with lines showing the recomputation of time of death as mortlaity rates change at each birthday.

```
[OpenM]
TraceToFile = true

[Parameter]
SimulationCases = 500

[EventTrace]
ReportStyle = readable
MaximumLines = 10000
ShowEnterSimulation = no
ShowExitSimulation = no
ShowSelfSchedulingEvents = no
ShowQueuedEvents = yes
ShowQueuedSelfSchedulingEvents = no
MinimumTime = -inf
MaximumTime = inf
SelectedEntities = 222
SelectedEvents = \
    FirstPregEvent, \
    Union1FormationEvent, \
    Union1DissolutionEvent, \
    Union2FormationEvent, \
    Union2DissolutionEvent, \
    UnionPeriod2Event
```

The line continuation character `\` is used to split the list of entity names into multiple lines for readbility and ease of editing.  It could have been specified on a single line.

The trace report looks like this:

```
         -inf               inf 00000222     Person.timeFirstPregEvent
         -inf               inf 00000222     Person.timeUnion1DissolutionEvent
         -inf               inf 00000222     Person.timeUnion1FormationEvent
         -inf               inf 00000222     Person.timeUnion2DissolutionEvent
         -inf               inf 00000222     Person.timeUnion2FormationEvent
         -inf               inf 00000222     Person.timeUnionPeriod2Event
    15.000000         81.828627 00000222     Person.timeFirstPregEvent
    15.000000         58.463729 00000222     Person.timeUnion1FormationEvent
    17.500000         18.987406 00000222     Person.timeFirstPregEvent
    17.500000         18.198452 00000222     Person.timeUnion1FormationEvent
    18.198452   EVENT ********* 00000222 Person.Union1FormationEvent (age=18.198452)
    18.198452         20.173365 00000222     Person.timeFirstPregEvent
    18.198452         53.059542 00000222     Person.timeUnion1DissolutionEvent
    18.198452               inf 00000222     Person.timeUnion1FormationEvent
    18.198452               inf 00000222     Person.timeUnion2DissolutionEvent
    18.198452               inf 00000222     Person.timeUnion2FormationEvent
    18.198452         21.198452 00000222     Person.timeUnionPeriod2Event
    19.198452         19.944885 00000222     Person.timeUnion1DissolutionEvent
    19.198452               inf 00000222     Person.timeUnion2DissolutionEvent
    19.944885   EVENT ********* 00000222 Person.Union1DissolutionEvent (age=19.944885)
    19.944885         43.387166 00000222     Person.timeFirstPregEvent
    19.944885               inf 00000222     Person.timeUnion1DissolutionEvent
    19.944885               inf 00000222     Person.timeUnion1FormationEvent
    19.944885               inf 00000222     Person.timeUnion2DissolutionEvent
    19.944885         20.010964 00000222     Person.timeUnion2FormationEvent
    20.000000         55.173852 00000222     Person.timeFirstPregEvent
    20.000000               inf 00000222     Person.timeUnion1FormationEvent
    20.010964   EVENT ********* 00000222 Person.Union2FormationEvent (age=20.010964)
    20.010964         20.212818 00000222     Person.timeFirstPregEvent
    20.010964               inf 00000222     Person.timeUnion1DissolutionEvent
    20.010964               inf 00000222     Person.timeUnion1FormationEvent
    20.010964         59.958810 00000222     Person.timeUnion2DissolutionEvent
    20.010964               inf 00000222     Person.timeUnion2FormationEvent
    20.212818   EVENT ********* 00000222 Person.FirstPregEvent (age=20.212818)
    20.212818               inf 00000222     Person.timeFirstPregEvent
    20.212818               inf 00000222     Person.timeUnion1DissolutionEvent
    20.212818               inf 00000222     Person.timeUnion1FormationEvent
    20.212818               inf 00000222     Person.timeUnion2DissolutionEvent
    20.212818               inf 00000222     Person.timeUnion2FormationEvent
    21.010964               inf 00000222     Person.timeUnion1DissolutionEvent
    21.010964               inf 00000222     Person.timeUnion2DissolutionEvent
    21.198452   EVENT ********* 00000222 Person.UnionPeriod2Event (age=21.198452)
    21.198452               inf 00000222     Person.timeUnionPeriod2Event
    22.500000               inf 00000222     Person.timeFirstPregEvent
    22.500000               inf 00000222     Person.timeUnion1FormationEvent
    23.010964               inf 00000222     Person.timeUnion1DissolutionEvent
    23.010964               inf 00000222     Person.timeUnion2DissolutionEvent
    25.000000               inf 00000222     Person.timeFirstPregEvent
    25.000000               inf 00000222     Person.timeUnion1FormationEvent
    25.010964               inf 00000222     Person.timeUnion1DissolutionEvent
    25.010964               inf 00000222     Person.timeUnion2DissolutionEvent
    27.500000               inf 00000222     Person.timeFirstPregEvent
    27.500000               inf 00000222     Person.timeUnion1FormationEvent
    29.010964               inf 00000222     Person.timeUnion1DissolutionEvent
    29.010964               inf 00000222     Person.timeUnion2DissolutionEvent
    30.000000               inf 00000222     Person.timeFirstPregEvent
    30.000000               inf 00000222     Person.timeUnion1FormationEvent
    32.500000               inf 00000222     Person.timeFirstPregEvent
    32.500000               inf 00000222     Person.timeUnion1FormationEvent
    33.010964               inf 00000222     Person.timeUnion1DissolutionEvent
    33.010964               inf 00000222     Person.timeUnion2DissolutionEvent
    35.000000               inf 00000222     Person.timeFirstPregEvent
    35.000000               inf 00000222     Person.timeUnion1FormationEvent
    37.500000               inf 00000222     Person.timeFirstPregEvent
    37.500000               inf 00000222     Person.timeUnion1FormationEvent
    40.000000               inf 00000222     Person.timeFirstPregEvent
    40.000000               inf 00000222     Person.timeUnion1FormationEvent
```

No events of interest occurred in `entity_id` 222 after `UnionPeriod2Event`.  On the other hand, this entity does not probe what might happen if a first birth had not already occurred prior to `UnionPeriod2Event`.

In this trace report, we see the recomputation of future events being triggered by other events.  Recomputations are triggered by changes in an entity's attributes, and that only happens at events.  The report shows, however, a recomputation of the time of event `Union1DissolutionEvent` occurring at time=21.010964 with no associated event.  This must be due to a self-scheduling event absent from the report.  It is also a little odd to see the time for event `Union1DissolutionEvent` occurring long after the end of the first union.

[[back to worked example]](#worked-example)  
[[back to topic contents]](#topic-contents)

#### 9. Probe a time window

To probe in detail what's happening in `entity_id` 222 around the time of the event ommitted from the report, turn on `ShowSelfSchedulingEvents` and `ShowQueuedSelfSchedulingEvents`, and set up a time restriction window by setting  
`MinimumTime=20.212817` and `MaximumTime=21.198453`.

```
[OpenM]
TraceToFile = true

[Parameter]
SimulationCases = 500

[EventTrace]
ReportStyle = readable
MaximumLines = 10000
ShowEnterSimulation = no
ShowExitSimulation = no
ShowSelfSchedulingEvents = yes
ShowQueuedEvents = yes
ShowQueuedSelfSchedulingEvents = yes
MinimumTime = 20.212817
MaximumTime = 21.198453
SelectedEntities = 222
SelectedEvents = \
    FirstPregEvent, \
    Union1FormationEvent, \
    Union1DissolutionEvent, \
    Union2FormationEvent, \
    Union2DissolutionEvent, \
    UnionPeriod2Event
```

The trace report looks like this:

```
    20.212818   EVENT ********* 00000222 Person.FirstPregEvent (age=20.212818)
    20.212818         20.212818 00000222     Person.trigger_entrances(parity_status,PS_PREGNANT)
    20.212818               inf 00000222     Person.timeFirstPregEvent
    20.212818               inf 00000222     Person.timeUnion1DissolutionEvent
    20.212818               inf 00000222     Person.timeUnion1FormationEvent
    20.212818               inf 00000222     Person.timeUnion2DissolutionEvent
    20.212818               inf 00000222     Person.timeUnion2FormationEvent
    20.212818   EVENT(SS) ***** 00000222 Person.trigger_entrances(parity_status,PS_PREGNANT) (age=20.212818)
    20.212818               inf 00000222     Person.trigger_entrances(parity_status,PS_PREGNANT)
    21.000000   EVENT(SS) ***** 00000222 Person.self_scheduling_int(age) (age=21.000000)
    21.000000         22.000000 00000222     Person.self_scheduling_int(age)
    21.000000   EVENT(SS) ***** 00000222 Person.self_scheduling_split(age,AGE_FERTILEYEARS) (age=21.000000)
    21.000000         22.000000 00000222     Person.self_scheduling_split(age,AGE_FERTILEYEARS)
    21.010964   EVENT(SS) ***** 00000222 Person.self_scheduling_split(active_spell_duration(in_union,true),UNION_DURATION) (age=21.010964)
    21.010964         23.010964 00000222     Person.self_scheduling_split(active_spell_duration(in_union,true),UNION_DURATION)
    21.010964               inf 00000222     Person.timeUnion1DissolutionEvent
    21.010964               inf 00000222     Person.timeUnion2DissolutionEvent
    21.198452   EVENT ********* 00000222 Person.UnionPeriod2Event (age=21.198452)
    21.198452               inf 00000222     Person.timeUnionPeriod2Event
```

The missing event is revealed to be the self-scheduling attribute `self_scheduling_split(active_spell_duration(in_union,true),UNION_DURATION)`.  
Perusing the RiskPaths code reveals that this self-scheduling attribute is assigned to the identity attribute `union_duration`, which is in turn used in the computation of the time of the `Union1DissolutionEvent` event.  The model code logic in `timeUnion1DissolutionEvent` leaves the event time at `inf`, as intended in the model design.

[[back to worked example]](#worked-example)  
[[back to topic contents]](#topic-contents)

### General information

A model  built with event trace capability can be run repeatedly with different trace options with no need to rebuild.

A model with event trace is intended for model development, not production.  It will output the following warning to the log whenever it is run:

```
Warning : possible performance impact - model built with event_trace = on
```

Trace output is disabled by default when a model is run.
Use `OpenM.TraceToFile` to enable it.

```
[OpenM]
TraceToFile = true
```

Setting `TraceToFile` to `true` enables output to the run's trace file, which is disabled by default.  See the subtopic [Trace file options](#trace-file-options) for a complete listing of trace file options.

Event trace output can be voluminous with default settings.

Event trace messages are produced by active entities only occur when an event occurs and 


[[back to topic contents]](#topic-contents)

### Event trace style


It is in the `modgen` trace report style and looks like this:
```
Person - actor_id=1 - case_seed=1 -  : event=timeDeathEvent - time=100.000000000000000
Person - actor_id=1 - case_seed=1 -  : event=timeFirstPregEvent - time=inf
Person - actor_id=1 - case_seed=1 -  : event=timeUnion1DissolutionEvent - time=inf
Person - actor_id=1 - case_seed=1 -  : event=timeUnion1FormationEvent - time=inf
Person - actor_id=1 - case_seed=1 -  : event=timeUnion2DissolutionEvent - time=inf
Person - actor_id=1 - case_seed=1 -  : event=timeUnion2FormationEvent - time=inf
Person - actor_id=1 - case_seed=1 -  : event=timeUnionPeriod2Event - time=inf
Person - actor_id=1 - case_seed=1 -  : event=scheduled - 0 - time=1.000000000000000
Person - actor_id=1 - case_seed=1 -  : event=timeDeathEvent - time=100.000000000000000
Person - actor_id=1 - case_seed=1 -  : event=scheduled - 0 - time=2.000000000000000
Person - actor_id=1 - case_seed=1 -  : event=timeDeathEvent - time=100.000000000000000
...
```

The default report style is `modgen` for consistency with the Modgen version of x-compatible models.
The [Test Models](#test-models) utility normalizes and transforms this style of event trace output to probe changes in the simulation at a micro level if a trace file is output by a model.


[[back to topic contents]](#topic-contents)

### Event trace columns

Each event trace message has 8 columns.  Columns 1 to 5 are always present, and columsn 6-8 may be empty, dependeing on the message.

  | Column  | Description
--|---------|------------
1 |Time     | The global time when the message was produced.
2 |Entity   | The type of entity which produced the message, e.g. `Person`.
3 |Age      | The age of the entity when it generated the message.
4 |Id       | The `entity_id` of the entity which generated the message.
5 |Trace    | The message kind, e.g. `EVENT` signifies a message for an event occurrence.
6 |Value    | A value associated with the message, e.g. the current value of an attribute.
7 |Name     | A name associated with the message, e.g. the name of an event or an attribute.
8 |Remarks  | Additional information about the message, e.g. the value of the attribute before it changed.


[[back to topic contents]](#topic-contents)

### Event trace messages

An event trace message

Kind of message           | Trace column   | Value column | Name column | Remarks column
--------------------------|---------|----------------|-------------|---------------
Event occurrence          | EVENT   |                | Event name  | 
Event future time         | queued  | future time | Event time function |  
Entity enters simulation  | ENTER   |             |             | Initial values of time and age when the entity enters the simulation.
Entity exits simulation   | EXIT    |             |             |
Attribute - initial       | attr    | initial value | attribute name |
Attribute - change        | attr    | current value | attribute name | Value of the attribute before the change
Link - initial            | link    | `entity_id` or `nullptr` | link name | Initial value of link when the entity enters the simulation
link - change             | link    | `entity_id` or `nullptr` | link name | Value of link before the change
multilink - initial       | multi   |             | multilink name | List of `entity_id` currenlty in the multilink
multilink - add           | multi++ | `entity_id` of added entity | multilink name |  List of `entity_id` currently in the multilink
multilink - remove        | multi-- | `entity_id` of removed entity | multilink name | List of `entity_id` currenlty in the multilink

[[back to topic contents]](#topic-contents)

### Event trace options

Option                         | Type | Default | Description
-------------------------------|------|---------|------------
ReportStyle                    | string | `modgen` | Must be either `readable` or `modgen`.
ShowEvents                     | yes/no | yes | Passes/blocks event occurrence message
ShowQueuedEvents               | yes/no | no | Passes/blocks future normal event time message
ShowQueuedSelfSchedulingEvents | yes/no | no | Passes/blocks future self-scheduling event time message
ShowQueuedUnchanged            | yes/no | no | Passes/blocks future event time message if time did not change
ShowEnterSimulation            | yes/no | yes | Show messages when an entity enters the simulation.  The remarks column shows the initial value of age and time when the entity enters the simulation.
ShowExitSimulation             | yes/no | yes | Show messages when an entity leaves the simulation
ShowSelfSchedulingEvents       | yes/no | no | Show events related to self-scheduling attributes such as `self_scheduling_int(age)`
ShowAttributes                 | yes/no | no | Set to `yes` to enable messages about initial values and changes to attributes, links, and multilinks
MinimumTime                    | floating point number | -inf | Only messages with global time >= this value will be shown.
MaximumTime                    | floating point number | +inf | Only messages with global time <= this value will be shown.
MinimumAge                     | floating point number | -inf | Only messages with entity age >= this value will be shown.
MaximumAge                     | floating point number | +inf | Only messages with entity age <= this value will be shown.
SelectedEntities               | comma separated list | empty | Each list element is an `entity_id`.  If the list is empty, messages are not restricted by `entity_id`.  Any final trailing comma is ignored.
ShowLinkedEntities             | yes/no | no | Any entity with a link to a currently traced entity will be traced.
SelectedEvents                 | comma separated list | empty | Restrict event messages to event names in this list. If the list is empty, messages are not restricted by event name.
SelectedAttributes             | comma separated list | empty | If empty, attribute messages are not shown.  Ignored if `ShowAttributes` is `no`, or if `SelectAllAttributes` is `yes`.
SelectAllAttributes            | yes/no  | no | If `yes`, ignores `SelectedAttributes` and outputs messages for all attributes.  Ignored if `ShowAttributes` is `no`.
NameColumnWidth                | integer | 40 | The width of the name column (column 7)
MaximumLines                   | integer | 100000 | A message is written to the trace saying that the line limit was exceeded.


[[back to topic contents]](#topic-contents)

### Trace file options

A number of `OpenM` options control if, how, and where the trace file is produced.
The following is extracted from `OM_ROOT/props/model/Model-example.ini`.

```
;# trace settings:
;# trace can be enabled/disabled for 3 independent streams:
;#   console         - cout stream
;#   "last run" file - trace file with specified name, overwritten on every model run
;#   "stamped" file  - trace file with unique name, created for every model run
;#
;# "stamped" name produced from "last run" name by adding time-stamp and/or pid-stamp, i.e.:
;#   trace.txt => trace.2012_08_17_16_04_59_148.987654.txt
;#
;# If trace to file is enabled
;# then existing "last run" trace file is overwritten even if model does not write anything to trace output
;
; TraceToConsole     = false      ; trace to console, default false
; TraceToFile        = false      ; trace to file
; TraceToStampedFile = false      ; trace to "stamped" file
; TraceFilePath      = trace.txt  ; trace file path, default: current/dir/modelExeName.trace.txt
; TraceUseTimeStamp  = false      ; use time-stamp in trace "stamped" file name
; TraceUsePidStamp   = false      ; use pid-stamp in trace "stamped" file name
; TraceNoMsgTime     = true       ; if true then do not prefix trace messages with date-time
; TraceRank          = false      ; if true then prefix trace messages with MPI process rank
```

[[back to topic contents]](#topic-contents)

### Trace file API

Trace output can be toggled off or on globally from model code if the model was built with event trace capability.
The API consists of the two functions

```cpp
void StartEventTrace(void);
void StopEventTrace(void);
```

These functions toggle on/off an additional restriction to the filters described in this topic. 

This can be useful in situations where the filtering functionality described in this topic is insufficient.
For example, a rare condition in model code can toggle event trace on to identify `event_id` subject to the condition, for subsequent probes.
Event trace is globally on at the beginning of a run, so an initial call to `StopEventTrace` at the beginning of a run (or case) is required for a subsequent call to `StartEventTrace` to have any effect.

[[back to topic contents]](#topic-contents)
