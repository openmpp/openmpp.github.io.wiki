[Home](home) > [Model Development Topics](Model-Development-Topics) > **Event Trace**

This topic describes a model developer feature to output detailed human-readable information on the time evolution of individual entities in a run.
 
#### Related topics
* [Model Code](model-code)

#### Topic contents
* [Introduction](#introduction) 
* [Quick start example](#quick-start-example) Worked example using RiskPaths to enable event trace
* [Trace Output](#trace-output) The different kinds of trace output

### Introduction

Content to follow.
Mention and link to model run options wiki topic.

[[back to topic contents]](#topic-contents)

### Quick start example

This example uses the `RiskPaths` example model, found in the OpenM++ distribuiton at `OM_ROOT/models/RiskPaths`.

Step 1: Enable event trace in RiskPaths model code.

Edit the file `RiskPaths/code/TraceOptions.mpp`, and change the `event_trace` option to `on`:

```
options event_trace = on;
```

Rebuild the Release version of RiskPaths.  
In Windows, the model executable will be `RiskPaths/ompp/bin/RiskPaths.exe`.  
In Linux, the model executable will be `RiskPaths/ompp-linux/bin/RiskPaths`.  

Step 2: Create a model `ini` file for testing.

In the same folder as the RiskPaths executable, create a file named `Example.ini` with contents as follows:

```
[OpenM]
TraceToFile = true

[Parameter]
SimulationCases = 1
```

Step 3: Run RiskPaths with the default modgen report style.

From a command prompt, change the current directory to the directory of the RiskPaths executable, then type
```
RiskPaths -ini EventTrace.ini
```

In Windows, you can launch RiskPaths from inside Visual Studio by setting 
Project Properties > Configuration Properties > Debugging > Working Directory  
to `-ini EventTrace.ini` and  
Project Properties > Configuration Properties > Debugging > Working Directory  
to $(TargetDir)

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
```

Step 4: Run RiskPaths with readable trace output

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
```

[[back to topic contents]](#topic-contents)

### Trace Output

Content to follow.

[[back to topic contents]](#topic-contents)



