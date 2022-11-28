[Home](home) > [Model Development Topics](Model-Development-Topics) > **Illustrative Model `Align1`**

`Align1` is an experimental model which manipulates the event queue to align with external counts.
This topic contains some notes on the approach and implementation.

#### Related topics
* [Model Code](model-code)

#### Topic contents
* [Introduction](#introduction)
* [Experiment #1]
* [Experiment #2]

### Introduction

The `Align1` model is a proof of concept and testbed for dynamic calibration of time-based models using event queue look-ahead.  `Align1` steers itself to aggregate annual targets by reading and modifying the event queue dynamically at the beginning of each year.

`Align1` is based on the `NewTimeBased model` which is part of the ompp distribution.  It adds alignment apparatus in a new module `Calibration.mpp`.  `NewTimeBased` has a `Ticker` entity with a timekeeping `TickEvent` and `Person` entities with `Mortality` events.  `Align1` adds a new event CalibrationEvent to Ticker, which occurs at the same time as TickEvent but at lower priority.  The input parameter MortalityCalibrationTarget contains target mortality counts by year.  At the beginning of each year CalibrationEvent reads the event queue and counts the number of deaths scheduled to occur during that year.  If the count is higher than the target for the year, enough scheduled events are deferred to the subsequent year to hit the target.  If the count is lower than the target, enough scheduled events are advanced from subsequent years to the current year to hit the target.  The exact rules are mechanical and described in model code comments.  This process is repeated at the beginning of each year.

The events which are deferred or advanced to hit calibration targets are those which are closest to the upper boundary of the current calibration year.

The Default run has 10,000 Persons and sets MortalityCalibrationTarget to the mortality counts which would occur in the absence of calibration (using table MortalityCounts from a previous run with calibration off)

[[back to topic contents]](#topic-contents)

### Experiment #1

Here are results for a calibration run which set target mortality to 122 in each of the 20 years (122 is the average annual mortality in the 20 years with no calibration).

Year|Mortality (Default)|Target|Mortality (Calibrated)|Events Deferred|Events Advanced
----|-------------------|------|----------------------|---------------|---------------

0|141|122|122|19|0
1	|144	|122	|122	|41	|0
2	|114	|122	|122	|33	|0
3	|146	|122	|122	|57	|0
4	|142	|122	|122	|77	|0
5	|126	|122	|122	|81	|0
6	|129	|122	|122	|88	|0
7	|139	|122	|122	|105	|0
8	|111	|122	|122	|94	|0
9	|118	|122	|122	|90	|0
10	|112	|122	|122	|80	|0
11	|118	|122	|122	|76	|0
12	|102	|122	|122	|56	|0
13	|110	|122	|122	|44	|0
14	|104	|122	|122	|26	|0
15	|116	|122	|122	|20	|0
16	|114	|122	|122	|12	|0
17	|124	|122	|122	|14	|0
18	|112	|122	|122	|4	|0
19	|112	|122	|122	|0	|6

The algorithm attained the annual targets by deferring mortality events in each of the first 19 years and advancing 6 mortality events for the final year.
The annual targets are hit exactly because event times are not recalculated during the “year-in-progress” in this model.

[[back to topic contents]](#topic-contents)

### Experiment #2

This second experiment explored computational cost and scaling behaviour, using a run with 10 million Person entities.
With this population size, there were over 100,000 mortality events per year.
Three runs were done.
Run|Description|Time
---|-----------|---
1	|No calibration	|1m25s
2	|Calibration with targets=actual	|1m27s
3	|Calibration with targets=+/- 5% actual	|1m26s

Run 1 had calibration disabled.
Run 2 had calibration enabled, but the targets were the same as the results without calibration.  So, no adjustment of the event queue was done, but the event queue was probed each year.
Run 3 had random targets within +/- 5% of the original mortality results.  So calibration was doing some work with the event queue to hit the targets in run 3.

The table shows that the run times were indistinguishable.  For this model, anyway, the incremental cost of calibration was barely detectable.

[[back to topic contents]](#topic-contents)

### Remarks

1.	A natural way for continuous time models to calibrate is to tinker with the timing of events which “would have occurred anyway”.  This helps preserve aspects of model logic, since prohibited events remain prohibited under calibration.
2.	An event which was deferred or advanced by calibration will still have its event time recomputed if entity attributes change (perhaps to +inf if the entity is no longer eligible for the event).  This maintains aspects of the internal causative logic of the model, even under calibration.
3.	The ‘event censoring’ optimization should perhaps not be used in models using this calibration technique, since that might deplete the pool of future events which can be advanced into a calibration interval.  For example, in experiment 1 above, the 6 events which were advanced to year 19 to hit the target had original times beyond the end of the run (which ended at time=20).  They would have been right censored hence never placed in the queue.
4.	In the current version of CalibrationProbe, event times do not change during the simulation within a calibration window (year).  It might be interesting to add a birthday event to the model and have a mortality schedule which varies by single year of age, to make tests more realistic.
5.	The algorithm could be adapted to split a calibration interval (year) into sub-intervals (e.g. 10 equal intervals in each year), with recalculation of progress to the target for the current year.  That would allow the algorithm to adjust for interacting events during the simulation of the current year.  That would require counting events as they occur during the calibration interval, which was not needed in this version of CalibrationProbe.
6.	As the number of calibration targets increases, and if targets are classified by entity characteristics (e.g. age group), the code volume for calibration could become massive and error-prone (even though mechanical).  That makes it a tempting candidate for new supporting functionality to automate some aspects.


[[back to topic contents]](#topic-contents)


### Source code




