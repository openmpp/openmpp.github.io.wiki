[Home](home) > [Model Development Topics](Model-Development-Topics) > **Weighted Tabulation**

For case-based models, the `weighted_tabulation` option creates, for each entity, the built-in attribute `entity_weight` which scales the entity's contribution to tables.

#### Related topics
* [Model Code](model-code)
* [Population Size and Scaling](Population-Size-and-Scaling)

#### Topic contents
* [Introduction and Background](#introduction-and-background) 
* [Syntax and Use](#syntax-and-use) How to activate and use
* [Limitations](#limitations) Limitations of the current implementation

### Introduction and Background

Some case-based microsimulation models use micro-data directly from a survey, census, or administrative source.  Micro-data from such sources often has a weight associated with each observation which reflects the sampling design and maybe post-stratification or under-count adjustment.  Case weights can also be useful in microsimulation models which are not based on micro-data.  Such models instead generate cases synthetically from multivariate distributions.  They may deliberately over-sample portions of the synthetic population of particular interest, and then adjust for that oversampling by assigning a case weight equal to the reciprocal of the oversampling factor.

OpenM++ contains optional functionality to associate a weight with each entity.  That weight scales the contribution of the entity to table counts and sums.  The functionality facilitates assigning the same case weight to all of the entities in a case, which is generally necessary for coherence.  This can be helpful for models which have multiple entities in each case, e.g. ancillary family members of a core entity which may be created later in the simulation of the case.  The functionality also integrates with population scaling by computing and using the sum of case weights.

A time-based microsimulation model simulates interacting entities.  It is unclear how one might validly represent an interaction of entities which have non-equal weights.  Instead, for time-based models based on weighted micro-data, a micro-data record is typically cloned or sampled based on its weight to produce a starting population of entities whose weights are all equal.  Such an equal-weighted population can represent a real-world population of a different size by using population scaling, rather than by assigning a weight to each entity with all weights being equal.  The end result is the same, but population scaling is more efficient for memory and computation compared to identical entity weights.  For this reason, entity weights can be activated only for case-based models in OpenM++.  To have a time-based model represent a real population of a different size, use population scaling.

[[back to topic contents]](#topic-contents)

### Syntax and Use

By default, entities are unweighted.  To activate entity weights, include the statement

```cpp
options weighted_tabulation = on;
```
in the source code of a case-based model.  A natural place to insert this statement is the module `ompp_framework.ompp`.
If weighting is turned on in a time-based model, an error message like the following is emitted:
```
error : weighted tabulation is not allowed with a time-based model, use population scaling instead.
```

When weighting is turned on, each entity has a new built-in attribute named `entity_weight`, of type `double`.  Usually model code does not assign a value directly to `entity_weight`.  Instead, before entities are created for the case, model code sets the weight of the case itself by calling the function `set_initial_weight`, as in the following contrived example:

```cpp
void CaseSimulation(case_info &ci)
{
    extern void SimulateEvents(); // defined in a simulation framework module

    // Provide the weight used to initialize the entity_weight attribute for new entities
    set_initial_weight(2.0);

    // For Modgen-compatible models, use the following instead
    //SetCaseWeight(2.0);

    // Initialize the person entity
    auto prPerson = new Person();
    prPerson->Start();

    // Simulate events until there are no more.
    SimulateEvents();
}
```

Calling `set_initial_weight` before creating any entities in the case ensures that the built-in attribute `entity_weight` will have that same value for all entities in the case.  The call to `set_initial_weight` also enables the calculation of the sum of case weights.  That sum of weights is used to correctly scale the population to a specified size if the model uses population scaling.  For this to work correctly, `set_initial_weight` must be called exactly once in the logic of the case, before any entities in the case are created.

[[back to topic contents]](#topic-contents)

### Limitations

Weighted tabulation works for table statistics based on counts and sums.  It does not yet work for ordinal statistics such as median or the gini coefficient.  Such statistics will be computed ignoring weights, i.e. as though all weights are 1.0.  If a table uses ordinal statistics and `weighted_tabulation` is on, the OpenM++ compiler will issue a warning.  For example, the table 

```cpp
table Person DurationOfLife //EN Duration of Life
{
    {
        value_in(alive),                //EN Population size
        min_value_out(duration()),      //EN Minimum duration of life decimals=4
        max_value_out(duration()),      //EN Maximum duration of life decimals=4
        duration() / value_in(alive),   //EN Life expectancy decimals=4
        P50(value_out(duration()))      //EN Median duration of life decimals=4
    }    //EN Demographic characteristics
};
```

would generate a warning like

```
warning : weighting is not supported for ordinal 'P50' in table 'DurationOfLife'
                in symbol ' accumulator 4: P50(value_out(interval(duration())))'
```


[[back to topic contents]](#topic-contents)
