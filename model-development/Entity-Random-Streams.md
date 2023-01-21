[Home](home) > [Model Development Topics](Model-Development-Topics) > **Entity Random Streams**

The `entity_random_streams` option enables distinct random number generator (RNG) streams for individual entities.
This can help maintain coherence between runs of time-based models,
but requires additional memory in entities to maintain RNG state.

#### Related topics
* [Model Code](model-code)

#### Topic contents
* [Introduction and Background](#introduction-and-background) 
* [Syntax and Use](#syntax-and-use) How to activate and use 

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

`options entity_random_streams = Person;`

Multiple statements allowed, one for each entity.

Normal behaviour of random streams in PreSimulation.
Normal behaviour of random streams in other entities.

For entities named in `entity_random_streams`, the streams used in the entity are maintained at the entity level.

Streams are seeded using the result of `get_entity_key`, combined with the run seed, member seed (and for case-based models with the case seed).

[[back to topic contents]](#topic-contents)


