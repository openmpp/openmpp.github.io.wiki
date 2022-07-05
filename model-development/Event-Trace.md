[Home](home) > [Model Development Topics](Model-Development-Topics) > **Event Trace**

This topic describes a model developer feature which reports the detailed evolution of individual entities in a simulation.
 
#### Related topics
* [Model Code](model-code)

#### Topic contents
* [Introduction](#introduction) 
* [Quick start](#quick-start) How to build and run a model with event trace capability
* [Worked example](#worked-example) How to use EventTrace filters to probe a model
* [Trace Output](#trace-output) The different kinds of trace output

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
* [3. Run with default report style](#1-enable-event-trace) 
* [4. Run with readable report style](#1-enable-event-trace) 

[[back to topic contents]](#topic-contents)

#### 1. Enable event trace

Edit the file `RiskPaths/code/TraceOptions.mpp`, and change the `event_trace` option to `on`:

```
options event_trace = on;
```

Rebuild the Release version of RiskPaths.  
In Windows, the model executable will be `RiskPaths/ompp/bin/RiskPaths.exe`.  
In Linux, the model executable will be `RiskPaths/ompp-linux/bin/RiskPaths`.  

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

[[back to quick start]](#quick-start)  
[[back to topic contents]](#topic-contents)

#### 3. Run with default report style

From a command prompt, change the current directory to the directory of the RiskPaths executable, then type
```
RiskPaths -ini EventTrace.ini
```

In Windows, you can launch RiskPaths from inside Visual Studio by setting 
Project Properties > Configuration Properties > Debugging > Working Directory  
to `-ini EventTrace.ini` and  
Project Properties > Configuration Properties > Debugging > Working Directory  
to `$(TargetDir)`  
Then, do `Debug > Start without debugging` or Press Ctrl-F5.

A file named `RiskPaths.trace.txt` should be present in the directory, and the first few lines (in the default modgen-style trace output) should look like this:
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

[[back to quick start]](#quick-start)  
[[back to topic contents]](#topic-contents)

#### 4. Run with readable report style

Add a new section `[EventTrace]` to `TraceOptions.ini` as follows:

```
[OpenM]
TraceToFile = true

[Parameter]
SimulationCases = 1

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

### Trace Output

Content to follow.

[[back to topic contents]](#topic-contents)



