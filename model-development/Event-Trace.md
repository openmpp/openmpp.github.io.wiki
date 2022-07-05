[Home](home) > [Model Development Topics](Model-Development-Topics) > **Event Trace**

This topic describes a model developer feature which reports on the evolution of individual entities during a simulation.
 
#### Related topics
* [Model Code](model-code)
* [Test Models](test-models)

#### Topic contents
* [Introduction](#introduction) 
* [Quick start](#quick-start) How to build and run a model with event trace capability
* [Worked example](#worked-example) The quick start is continued to probe model entities
* [EventTrace filters](#trace-output) EventTrace filters
* [Trace file options](#trace-file-options) Trace file options

### Introduction

The [Quick Start]](#quick-start) section contains important information on how to build a model capable of doing event trace, and how to enable that capability in a model run.  The 
is topic relies on a worked example using the RiskPaths model.
Model developers are encouraged to work through the Quick start and Worked example 

Mention and link to model run options wiki topic.

[[back to topic contents]](#topic-contents)

### Quick start

This quick start example uses the `RiskPaths` model found in the OpenM++ distribution at `OM_ROOT/models/RiskPaths`.

This subtopic contains the following sections:

* [1. Enable event trace](#1-enable-event-trace) 
* [2. Create a model `ini` file](#2-create-a-model-ini-file) 
* [3. Run with default report style](#3-run-with-default-report-style) 
* [4. Run with readable report style](#4-run-with-readable-report-style) 

[[back to topic contents]](#topic-contents)

#### 1. Enable event trace

Edit the file `RiskPaths/code/TraceOptions.mpp`, and change the `event_trace` option to `on`:

```
options event_trace = on;
```

Rebuild the Release version of RiskPaths.  
In Windows, the model executable will be `RiskPaths/ompp/bin/RiskPaths.exe`.  
In Linux, the model executable will be `RiskPaths/ompp-linux/bin/RiskPaths`.  

Once a model is built with event trace enabled, it can be run repeatedly with different trace options with no need to rebuild.

[[back to quick start]](#quick-start)  
[[back to topic contents]](#topic-contents)

#### 2. Create a model `ini` file

In the same folder as the RiskPaths executable, create a file named `Example.ini` with contents as follows:

```
[OpenM]
TraceToFile = true

[Parameter]
SimulationCases = 5
```

Setting `TraceToFile` to `true` enables creation and output to the run's trace file (it is disabled by default).  See the subtopic [Trace file options](#trace-file-options) for a complete listing of trace file options.

Event trace output can be voluminous with default settings, so the number of cases in the run is reduced from 5,000 to 5.

[[back to quick start]](#quick-start)  
[[back to topic contents]](#topic-contents)

#### 3. Run with default report style

From a command prompt, change the current directory to the directory of the RiskPaths executable, then run the model using the `ini` file created in the previous step:
```
RiskPaths -ini Example.ini
```

In Windows, you can launch RiskPaths from inside Visual Studio by setting  
Project Properties > Configuration Properties > Debugging > Working Directory  
to `-ini Example.ini` and  
Project Properties > Configuration Properties > Debugging > Working Directory  
to `$(TargetDir)`  
Then, do `Debug > Start without debugging` or Press Ctrl-F5 to launch the model.

The run trace file `RiskPaths.trace.txt` should now be present, in the default model report style:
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

The modgen report style is produced by default to be consistent with the Modgen version of x-compatible models.
The [Test Models](test-models) utility normalizes and transforms this style of output to probe changes in the simulation of individual if event trace is enabled.

```

[[back to quick start]](#quick-start)  
[[back to topic contents]](#topic-contents)

#### 4. Run with readable report style

Add a new section `[EventTrace]` to `TraceOptions.ini` as follows:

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
RiskPaths -ini EventTrace.ini -OpenM.IniAnyKey true 
```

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

[[back to quick start]](#quick-start)  
[[back to topic contents]](#topic-contents)

#### 5. Run with EventTrace options

Change `Example.ini` 

[[back to quick start]](#quick-start)  
[[back to topic contents]](#topic-contents)

### Worked example

This section continues the [quick start](#quick-start) example to explore using EventTrace filters to find and probe entities in the simulation.

This subtopic contains the following sections:

* [5. Finding entities having an event](#1-enable-event-trace) 
* [6. Probing conditional event times](#2-create-a-model-ini-file) 
* [7. ](#3-run-with-default-report-style) 
* [8. ](#4-run-with-readable-report-style) 

[[back to topic contents]](#topic-contents)

#### 5. Finding entities with an event

RiskPaths was designed to probe how fertility and first unions can affect second unions.  To verify how the model is working, EventTrace filters will be set to probe only the 

[[back to worked example]](#worked-example)  
[[back to topic contents]](#topic-contents)



### Trace file options

There are a number of `OpenM` options which control the trace file.
The following is extracted from the file `OM_ROOT/props/model/Model-example.ini`.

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
