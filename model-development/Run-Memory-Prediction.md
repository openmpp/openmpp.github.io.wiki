[Home](home) > [Model Development Topics](Model-Development-Topics) > **Run memory prediction**

**This topic is under construction and/or revision.**

Topic summary, two sentences max.

#### Related topics
* [Model Resource Use](Model-Resource-Use)

#### Topic contents
* [Introduction and outline](#introduction-and-outline) 

### Introduction and outline

Content to follow.

GMM Run #1 10k ompp_options.ompp:

```cpp
//
// model resource options
// 

options resource_use = on; // collect and report resource use information at run-time.

// The following memory prediction options statements
//   for GMM were generated on 2023-04-01 18:03:36.340
//   using as popsize the parameter StartingPopulationSize = 10000
options memory_popsize_parameter = StartingPopulationSize;
options memory_MB_constant_per_instance = 0;        // was 1
options memory_MB_constant_per_sub = 4;        // was 5
options memory_MB_popsize_coefficient = 0.002142; // was 0.002000
options memory_safety_factor = 1.10;
```

GMM Run #1 10k log:


```
2025-03-24 00:41:28.423    *****************************
2025-03-24 00:41:28.424    *  Resource Use Prediction  *
2025-03-24 00:41:28.425    *****************************
2025-03-24 00:41:28.426
2025-03-24 00:41:28.427      +--------------------------------+
2025-03-24 00:41:28.428      | Resource Use by Persistence    |
2025-03-24 00:41:28.429      +------------------------+-------+
2025-03-24 00:41:28.431      | Persistence            |    MB |
2025-03-24 00:41:28.433      +------------------------+-------+
2025-03-24 00:41:28.434      | Constant per instance  |     0 |
2025-03-24 00:41:28.435      | Constant per sub       |     6 |
2025-03-24 00:41:28.436      | Variable by popsize    |    21 |
2025-03-24 00:41:28.437      +------------------------+-------+
2025-03-24 00:41:28.438      | Total                  |    28 |
2025-03-24 00:41:28.440      +------------------------+-------+
2025-03-24 00:41:28.441
2025-03-24 00:41:28.442       // The following memory prediction options statements
2025-03-24 00:41:28.443       //   for GMM were generated on 2025-03-24 00:33:34.852
2025-03-24 00:41:28.444       //   using as popsize the parameter StartingPopulationSize = 10000
2025-03-24 00:41:28.445       options memory_popsize_parameter = StartingPopulationSize;
2025-03-24 00:41:28.446       options memory_MB_constant_per_instance = 0;        // was 0
2025-03-24 00:41:28.448       options memory_MB_constant_per_sub      = 6;        // was 4
2025-03-24 00:41:28.449       options memory_MB_popsize_coefficient   = 0.002169; // was 0.002142
2025-03-24 00:41:28.451       options memory_safety_factor            = 1.10;
```

GMM Run #2 100k ompp_options.ompp:

```
//
// model resource options
// 

//options resource_use = on; // collect and report resource use information at run-time.

// The following memory prediction options statements
//   for GMM were generated on 2025-03-24 00:33:34.852
//   using as popsize the parameter StartingPopulationSize = 10000
options memory_popsize_parameter = StartingPopulationSize;
options memory_MB_constant_per_instance = 0;        // was 0
options memory_MB_constant_per_sub = 6;        // was 4
options memory_MB_popsize_coefficient = 0.002169; // was 0.002142
options memory_safety_factor = 1.10;
```

GMM Run #2 100k Log:

```
2025-03-24 00:55:43.392 member=0 Predicted memory required = 245 MB per parallel sub and 0 MB per instance
...
2025-03-24 02:20:05.173 Process peak memory usage: 637.01 MB
...
```

GMM Run #3 110k Log:






[[back to topic contents]](#topic-contents)
