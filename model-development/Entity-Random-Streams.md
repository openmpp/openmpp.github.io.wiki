[Home](home) > [Model Development Topics](Model-Development-Topics) > **Entity Random Streams**

The `entity_random_streams` option enables distinct random number generator (RNG) streams for individual entities.
This can help maintain coherence between runs of time-based models,
but requires additional memory in entities to maintain RNG state.

#### Related topics
* [Model Code](model-code)
* [Microdata Output](Microdata-Output): Activating and using microdata output

#### Topic contents
* [Introduction and Background](#introduction-and-background) 
* [Syntax and Use](#syntax-and-use) How to activate and use 
* [Worked Example](#worked-example) Worked example using IDMM

### Introduction and Background

*under construction*

Quick review of RNG streams.

```cpp
    double x = RandUniform(1);
    double y = RandNormal(2);
    double z = RandPoisson(3);
```

[[back to topic contents]](#topic-contents)

### Syntax and Use

*under construction*

`options entity_has_rng_streams = Host;`
`options entity_has_rng_streams = Ticker;`

Multiple statements allowed, one for each entity for which local streams are desired.

Normal behaviour of random streams in PreSimulation, and in Simulation (to create a starting population, for example, as in IDMM).
Normal behaviour of random streams in other entities which were not named using the `entity_has_rng_streams` option.

For entities named in `entity_has_rng_streams`, the streams used in the entity are maintained at the entity level.

Streams are seeded using the result of `get_entity_key`, combined with the run seed, member seed (and for case-based models with the case seed).

[[back to topic contents]](#topic-contents)

### Worked example

*under construction*

Refer to coherence example using IDMM example in Microdata Output

* Similar example here, but using two runs Run1 and Run2 of IDMM, with `InitialDiseasePrevalence` very slightly higher to generate at least one (but very few) additional infected Hopsts at the beginning of the simulation.
* Use Microdata Output to show decoherence in disease phase at end of runs
* Perhaps, measure coherence between two runs over time, by output microdata at time steps.
* Turn on local rng for Host entities, repeat Run1 and Run2
* Use Microdata Output to show coherence in disease phase at end of runs (or evolution over time).

[[back to topic contents]](#topic-contents)

