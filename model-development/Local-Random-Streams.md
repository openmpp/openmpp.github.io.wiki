[Home](home) > [Model Development Topics](Model-Development-Topics) > **Local Random Streams**

The `local_random_streams` option enables distinct random number generator (RNG) streams for individual entities.
This can help maintain coherence between runs of time-based models,
but requires additional memory in entities to maintain RNG state.

#### Related topics
* [Model Code](model-code)
* [Microdata Output](Microdata-Output): Activating and using microdata output

#### Topic contents
* [Introduction and Background](#introduction-and-background) 
* [Syntax and Use](#syntax-and-use) How to activate and use 
* [Illustrative Example](#illustrative-example) Illustrative example using IDMM

### Introduction and Background

*under construction*

Decoherence is a difference in the simulation of the same entity in two runs which cannot be explained by differences in inputs of the two runs.

For example, 


measured as the count of entities with differing characteristics.



Quick review of RNG streams.

```cpp
    double x = RandUniform(1);
    double y = RandNormal(2);
    double z = RandPoisson(3);
```

Decoherence control using independent RNG streams is applicable to case-based models which have more than one entity of a give type per case, or to time-based models.

[[back to topic contents]](#topic-contents)

### Syntax and Use

*under construction*

`options local_random_streams = Host;`
`options local_random_streams = Ticker;`

Multiple statements allowed, one for each entity for which local streams are desired.

During model build, a message like
```
Entity 'Host' has 11 local random streams, of which 1 are Normal
```
will be issued for each entity with local random streams.

If an entity with local RNG streams calls `RandUniform`, `RandNormal`, or `RandLogistic` to initialize attributes before it enters the simulation, e.g. in a `Start` function, the built-in function `initialize_local_random_streams()` must be called first.
The function `initialize_local_random_streams()` calls `get_entity_key()`, so be sure that any attributes used by `get_entity_key()` have been assigned first.

Otherwise, a run-time error like

```
Simulation error: RandUniform called with uninitialized local random streams.
```

If there are no RNG calls before the entity enters the simulation, it is not necessary to call `initialize_local_random_streams()` when initializing the entity.

Model code can call `initialize_local_random_streams` even if the entity has no local RNG streams (no effect).

Normal behaviour of random streams in `PreSimulation`, and in `Simulation` (to create a starting population, for example, as in IDMM).
Normal behaviour of random streams in other entities which were not named using the `local_random_streams` option.

For entities named in `local_random_streams`, the streams used in the entity are maintained at the entity level.

Streams are seeded using the value returned by `get_entity_key()`, combined with the run member (aka sub, replicate) and either the run seed for a time-based model or the case seed for a case-based model.

[[back to topic contents]](#topic-contents)

### Illustrative Example

*under construction*

This example is divided into the following sections:

#### Illustrative example sections

* [Summary](#summary) 
* [IDMM overview](#idmm-overview) 
* [`Base` run](#base-run) 
* [`Variant` run](#variant-run)
* [Base-Variance coherence](#base--variance-coherence)
* [IDMM differences](#idmm-differences) `IDMM` differences in this example

[[back to topic contents]](#topic-contents)

#### Summary

This example illustrates the effect of  local random streams vs. global random streams on simulation decoherence.
It uses the time-based `IDMM` model with minor modifications.
Microdata is output at 100 time points during the simulation, and later merged and compared between `Base` and `Variant` runs to measure how decoherence evolves as the simulation progresses.

Four runs are used in this example:

1. `Base` run with global random streams
2. `Variant` run with global random streams
3. `Base` run with local random streams
4. `Variant` run with local random streams

The 4 runs are very similar.
All 4 runs have the same number of hosts and an identical contact network.
A single parameter differs between `Variant` and `Base`.
The change in that parameter causes two entities to differ at the start of the `Variant` simulation. 

`Base` and `Variant` runs The `Variant` runs



[[back to illustrative example]](#illustrative-example)  
[[back to topic contents]](#topic-contents)

#### IDMM overview

`IDMM` simulates an interacting dynamic contact network of `Host` entities, together with a disease which can be transmitted over that contact network.
The contact network is initialized randomly at the start of the simulation.
During the simulation, each `Host` interacts with other `Hosts` during a contact event.
Each `Host` can its connected `Hosts` in a contact change event.
Optionally, a `Host` can change a connected `Host` in a contact event, if that host is infectious.

During a contact event, the disease can propagate between the two `Hosts`, depending on the disease status of each.
An infected `Host` progresses through 4 disease phases of fixed duration: susceptible, latent, infectious, immune.
On infection, the `Host` enters the latent phase, during which it is both asymptomatic and non-infectious.
After the latent phase, the `Host` enters an infectious phase during which it can infect another `Host` during a contact event.
After the infectious phase, the `Host` enters an immune phase.
After the immune phase, the `Host` returns to the susceptible state.

Before the simulation starts, all `Host` entities are in the susceptible state.
At the beginning of the simulation, a portion of the `Host` population is randomly infected.

For this example, some [mechanical changes](#idmm-differences) were made to the version of `IDMM` in the OpenM++ distribution.

[[back to illustrative example]](#illustrative-example)  
[[back to topic contents]](#topic-contents)


#### `Base` run

The `Base` run consists of 5,000 `Hosts` simulated for 100 time units, with the initial probability of infection set to 0.1000.
The `ini` file for the `Base` run looks like this:

```ini
[OpenM]
SubValues = 1
Threads = 1
RunName = Base

[Parameter]
NumberOfHosts = 5000
SimulationEnd = 100
InitialDiseasePrevalence = 0.1000

[Microdata]
ToDb = yes
Host = report_time, disease_phase, age_infected
```

501 `Hosts` are infected at the beginning of the simulation in the `Base` run.

The time evolution of the susceptible population in Run 1 (`Base` with global random streams) looks like this:

![Susceptible Hosts by time, Base (global)](./images/model_development/local_random_streams_susceptible_base_global.png "Susceptible Hosts by time, Base (global RNG)")

The same chart for Run 3 (`Base` with local random streams) looks like this:

![Susceptible Hosts by time, Base (local RNG)](./images/model_development/local_random_streams_susceptible_base_local.png "Susceptible Hosts by time, Base (local RNG)")

#### `Variant` run

The `Variant` run is the same as the `Base` run, except for a very slightly higher probability of initial infection of 0.1001 compared to 0.1000 in `Base`.

The `ini` file for the `Variant` run looks like this:

```ini
[OpenM]
SubValues = 1
Threads = 1
RunName = Variant

[Parameter]
NumberOfHosts = 5000
SimulationEnd = 100
InitialDiseasePrevalence = 0.1001

[Microdata]
ToDb = yes
Host = report_time, disease_phase, age_infected
```

503 `Hosts` are infected at the beginning of the simulation in the `Variant` run.
That's 2 more than in the `Base` run.

The time evolution of the susceptible population in Run 2 (`Variant` with global random streams) looks like this:

![Susceptible Hosts by time, Variant (global)](./images/model_development/local_random_streams_susceptible_variant_global.png "Susceptible Hosts by time, Variant (global RNG)")

The time evolution of the susceptible population in Run 4 (`Variant` with local random streams) looks like this:

![Susceptible Hosts by time, Variant (local)](./images/model_development/local_random_streams_susceptible_variant_local.png "Susceptible Hosts by time, Variant (local RNG)")


[[back to illustrative example]](#illustrative-example)  
[[back to topic contents]](#topic-contents)

#### Base-Variant coherence

The time evolution of coherence between `Base` and `Variant` runs with global random streams (runs 1 and 2) looks like this: 

![Base-Variant Coherence by time (global RNG)](./images/model_development/local_random_streams_coherence_global.png "Variant-Base coherence by time (global RNG)")

The plateau in coherence count at the beginning of the chart is actually 4998 which is too close to 5000 to see in the chart.  As described above, only 2 `Hosts` differ between `Base` and `Variant` at the beginning of the runs.

The time evolution of coherence between `Base` and `Variant` runs with local random streams (runs 3 and 4) looks like this: 

![Base-Variant Coherence by time (local RNG)](./images/model_development/local_random_streams_coherence_local.png "Variant-Base coherence by time (local RNG)")


[[back to illustrative example]](#illustrative-example)  
[[back to topic contents]](#topic-contents)

#### IDMM differences

*under construction*

Refer to coherence example using IDMM example in Microdata Output


`age_infected` is the age of the `Host` at the most recent infection, and is initialized to -1.
`age_infected` was added to `IDMM` to measure decoherence between runs.
It turned out that `disease_phase` did not work well to measure decoherence between runs, because 

A custom version of `get_microdata_key() was added to produce a unique microdata key.
A microdata record is output at each time unit to measure the evolution of coherence between two runs during the simulation.


* Similar example here, but using two runs Run1 and Run2 of IDMM, with `InitialDiseasePrevalence` very slightly higher to generate at least one (but very few) additional infected Hopsts at the beginning of the simulation.
* Use Microdata Output to show decoherence in disease phase at end of runs
* Perhaps, measure coherence between two runs over time, by output microdata at time steps.
* Turn on local rng for Host entities, repeat Run1 and Run2
* Use Microdata Output to show coherence in disease phase at end of runs (or evolution over time).

[[back to illustrative example]](#illustrative-example)  
[[back to topic contents]](#topic-contents)

