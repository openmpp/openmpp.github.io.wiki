[Home](home) > [Model Development Topics](Model-Development-Topics) > **Model Metrics Report**

This topic describes and illustrates the Model Metrics Report produced by the OpenM++ compiler.
The report shows compiler inputs and outputs, model inputs and outputs, selected objects, and maintained dependencies.

#### Related topics
* [Model Code](model-code): How model code is organized into modules, syntactic islands, and C++
* [Model Resource Use](Model-Resource-Use): Activating and interpreting information about model resource use

#### Topic contents
* [Introduction](#introduction)
* [Code input and output](#code-input-and-output)
* [Model input and output](#model-input-and-output)
* [Selected objects](#selected-objects)
* [Maintained dependencies](#maintained-dependencies)

### Introduction

To follow.

```
Model Metrics for RiskPaths 2023-10-13

```

[[back to topic contents]](#topic-contents)

### Code input and output

```
+---------------------------------+
| CODE INPUT (model source code)  |
+---------------+-------+---------+
| Source        | Files |   Lines |
+---------------+-------+---------+
| Model modules |    14 |    1504 |
|   Islands     |       |     286 |
|   C++         |       |    1218 |
| Use modules   |     9 |    1707 |
+---------------+-------+---------+
| Total         |    23 |    3211 |
+---------------+-------+---------+
Note: Does not include parameter data.
```


```
+---------------------------------+
| CODE OUTPUT (generated C++)     |
+---------------+-------+---------+
| C++           | Files |   Lines |
+---------------+-------+---------+
| Declarations  |     3 |    1395 |
| Definitions   |     1 |    3766 |
+---------------+-------+---------+
| Total         |     4 |    5161 |
+---------------+-------+---------+
Note: Does not include C++ initializers for burned-in parameter data.
```

[[back to topic contents]](#topic-contents)

### Model input and output

```
+----------------------------------+
| MODEL INPUT (parameters)         |
+---------------+-------+----------+
| Kind          | Count |    Cells |
+---------------+-------+----------+
| Visible       |     2 |       18 |
| Hidden        |     7 |      133 |
| Burned-in     |     0 |        0 |
| Derived       |     0 |        0 |
+---------------+-------+----------+
| Total         |     9 |      151 |
+---------------+-------+----------+
Note: Burned-in includes fixed and suppressed parameters.
```

```
+----------------------------------+
| MODEL OUTPUT (tables)            |
+---------------+-------+----------+
| Kind          | Count |    Cells |
+---------------+-------+----------+
| Entity        |       |          |
|   Visible     |     2 |      205 |
|   Hidden      |     5 |      148 |
| Derived       |       |          |
|   Visible     |     0 |        0 |
|   Hidden      |     0 |        0 |
+---------------+-------+----------+
| Total         |     7 |      353 |
+---------------+-------+----------+
Note: Cells includes margins and expression dimension.
```

[[back to topic contents]](#topic-contents)

### Selected objects

```
+---------------------------+
| OBJECTS (selected)        |
+-------------------+-------+
| Description       | Count |
+-------------------+-------+
| Language (human)  |     2 |
| Enumeration       |       |
|   Classification  |     4 |
|   Range           |     1 |
|   Partition       |     4 |
|   Aggregation     |     1 |
| Input/Output      |       |
|   Parameter       |     9 |
|   Table           |     7 |
|   Group           |     6 |
| Entity            |       | 
|   Set             |     0 |
|   Link            |     0 |
|   Attribute       |    38 |
|   RNG             |     6 |
+-------------------+-------+
```

[[back to topic contents]](#topic-contents)

### Maintained dependencies

```
+---------------------------------+
| MAINTAINED DEPENDENCIES         |
| (in generated C++ runtime code) |
+-------------------------+-------+
| Dependency              | Count |
+-------------------------+-------+
| Reciprocal link         |     0 |
| Attribute maintenance   |       |
|   Identity              |    18 |
|   Derived               |    23 |
|   Multilink aggregate   |     0 |
| Table dimension/filter  |     8 |
| Set dimension/filter    |     0 |
| Event maintenance       |    17 |
+-------------------------+-------+
| Total                   |    66 |
+-------------------------+-------+
```


[[back to topic contents]](#topic-contents)
