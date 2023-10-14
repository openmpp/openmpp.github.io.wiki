[Home](home) > [Model Development Topics](Model-Development-Topics) > **Model Metrics Report**

This topic describes and illustrates the Model Metrics Report produced by the OpenM++ compiler.
The report shows compiler inputs and outputs, model inputs and outputs, selected objects, and maintained dependencies.

#### Related topics
* [Model Code](model-code): How model code is organized into modules, syntactic islands, and C++
* [Model Resource Use](Model-Resource-Use): Activating and interpreting information about model resource use

#### Topic contents
* [Introduction](#introduction)
* [Code input](#code-input)
* [Code output](#code-output)
* [Model input](#model-input)
* [Model output](#model-output)
* [Selected objects](#selected-objects)
* [Maintained dependencies](#maintained-dependencies)

### Introduction

The OpenM++ compiler (`omc`) produces a Model Metrics report in the file `MODEL/ompp/src/ModelMetrics.txt`
(`MODEL/ompp-linux/src/ModelMetrics.txt` on Linux).
The report consists of 6 tables with summary information about
the model specification, structure, and implementation.

It contains information about the size and complexity of
* the model source code base
* the user interface
* the model's implicit causative web

The report provides general information about the model, not about a run of the model.
For information about a model run, see
[Model Resource Use](Model-Resource-Use).

The report begins with a title line like
```
Model Metrics for RiskPaths 2023-10-13
```

which gives the model name and the date of compilation.

The remainder of this topic describes each of the 6 tables in turn using the `RiskPaths` model as an example.

[[back to topic contents]](#topic-contents)

### Code input

The `CODE INPUT` table reports on the model code read by `omc`.
Here it is for `RiskPaths`:
```
+-----------------------------------+
| CODE INPUT (model source code)    |
+-----------------+-------+---------+
| Source          | Files |   Lines |
+-----------------+-------+---------+
| Model-specific  |    14 |    1504 |
|   Islands       |       |     286 |
|   C++           |       |    1218 |
| Common          |     9 |    1707 |
|   Islands       |       |      11 |
|   C++           |       |    1696 |
| Both            |    23 |    3211 |
|   Islands       |       |     297 |
|   C++           |       |    2914 |
+-----------------+-------+---------+
| Total           |    23 |    3211 |
+-----------------+-------+---------+
Note: Does not include parameter data.
```

The `Lines` column in `CODE INPUT` counts blank lines and comments.

The table groups the model source code files into two categories:
* model-specific files, i.e. all `*.mpp` and `*.ompp` modules in the `MODEL/code` folder
* common files supplied by OpenM++ specified in `use` statements

The model-specific `RiskPaths` source code consists of 1,504 lines in 14 `.mpp` and `.ompp` files.
An example of one of those 14 files is
`OM_ROOT/models/RiskPaths/code/PersonCore.mpp`,
which implements core functionality for the `Person` entity.

The common model code in `RiskPaths` consists of 1,707 lines
in 9 `.ompp` files which were were incorporated when the model was built.
An example of one of those 9 files is
`OM_ROOT/use/random/random_lcg41.ompp`,
which implements a family of simple and fast random number generators.

Common model code is specified in `use` statements.
The `use` statements in `RiskPaths` are in the model-specific file
`OM_ROOT/models/RiskPaths/code/ompp_framework.ompp`.
Common model code files can also contain `use` statements.

The `MODEL CODE` table sub classifies lines of code into two categories:
* Syntactic islands
* C++ code

A syntactic island is a section of declarative code written in the ompp language.
An example in `RiskPaths` is the declaration of the table `T01_LifeExpectancy`:
```cpp
table Person T01_LifeExpectancy //EN Life Expectancy
{
   {
      unit,               //EN Total simulated cases
      duration(),         //EN Total duration
      duration()/unit     //EN Life expectancy decimals=3
   }
};
```

A syntactic island starts with a keyword, e.g. `table`, and ends with a matching `;`.  

All model code which is not part of a syntactic island is C++ code.
C++ model source code implements C++ functions associated with events,
derived parameters,
and derived tables.
It can also include model-specific supporting functions declared in `custom.h`.

An example of C++ model code in `RiskPaths` is the function which implements the `DeathEvent`:

```cpp
void Person::DeathEvent()
{
   life_status = LS_NOT_ALIVE;
   Finish();
}
```

For more on model source code, see [Model Code](model-code).

The `CODE INPUT` table does not report on parameter value files read by `omc`
to publish the starting Default scenario (aka input set) for the model.
For `RiskPaths` these are the files `RiskPaths.dat` and `Framework.odat` in the folder
`OM_ROOT/models/RiskPaths/parameters/Default`.

[[back to topic contents]](#topic-contents)

### Code output

The `CODE OUTPUT` table contains summary information about C++ code generated by `omc`.
Here it is for `RiskPaths`:


```
+-----------------------------------+
| CODE OUTPUT (generated C++)       |
+-----------------+-------+---------+
| C++             | Files |   Lines |
+-----------------+-------+---------+
| Declarations    |     3 |    1395 |
| Definitions     |     1 |    3766 |
+-----------------+-------+---------+
| Total           |     4 |    5161 |
+-----------------+-------+---------+
Note: Does not include C++ initializers for burned-in parameter data.
```

`omc` uses the
 *declarative* model specification in syntactic islands to
 generate *procedural* C++ code which implements the model specification.

For `RiskPaths`,
the 297 lines in syntactic islands which specify the model were used to generate the 5,161 of C++ code to implement it.
Generally, model developers don't need to examine this generated C++ code.

The following 2 extracts show the code generated by `omc` for the internal function `om_side_effects_age_status`,
one of many internal C++ functions used to implement `RiskPaths`:

The function declaration is in the generated header file
`OM_ROOT/models/RiskPahts/ompp/src/om_declarations.h`.  
It looks like this:
```cpp
// model entity classes
class Person : public Entity<Person>
{
public:
    ...
    /// Implement side effects of changing age_status in entity Person.
    void om_side_effects_age_status(int om_old, int om_new);
    ...
};
```

The function definition is in the generated implementation file
`OM_ROOT/models/RiskPahts/ompp/src/om_definitions.cpp`.  
It looks like this:
```cpp
void Person::om_side_effects_age_status(int om_old, int om_new)
{

    // Code Injection: group=8, injector=formation_hazard
    // Maintain identity for 'formation_hazard'
    formation_hazard_update_identity();

    // Code Injection: group=8, injector=preg_hazard
    // Maintain identity for 'preg_hazard'
    preg_hazard_update_identity();

    // Code Injection: group=10, injector=FirstPregEvent
    // Recalculate time to event FirstPregEvent
    if (om_active) om_FirstPregEvent_om_event.make_dirty();

    // Code Injection: group=10, injector=Union1FormationEvent
    // Recalculate time to event Union1FormationEvent
    if (om_active) om_Union1FormationEvent_om_event.make_dirty();
}
```

This generated function handles the side-effects of a change in the `age_status` attribute of the `Person` entity.
It is automatically called if the value of `age_status` changes when an event occurs in a run.
This function
* Updates the identity attributes `formation_hazard` and `preg_hazard` because their declarations in syntactic islands use `age_status`.
* Marks for recalculation the future times of the events `FirstPregEvent` and `UnionFormationEvent`
because the time functions of those events use the `age_status` attribute,
which could affect those future times.
These 4 actions in `om_side_effects_age_status` are examples of [Maintained dependencies](#maintained-dependencies),
which have a table of their own in the Model Metrics Report.

This example illustrates that the C++ code generated by `omc` also contains generated comments and is formatted for readability.
This can help to understand the generated code if there's ever a need to examine or trace into it.

`omc` generates a one-line doxygen brief description in the implementation of symbols declared in syntactic islands,
like classifications, parameters, and attributes.
For example, the generated doxygen brief description of the `age_status` attribute looks like this:

```cpp
    /// attribute(identity) int: Current age interval
    age_status_om_type age_status;
```

The generated doxygen brief description says that `age_status` is an attribute,
more specifically an identity attribute, that its type is `int`,
and gives its human-language label `Current age interval`.
The doxygen brief description is parsed and understood by the Visual Studio or VSCode IDE,
allowing those IDE's to provide pop-up context the cursor is hovered over `age_status` in model source code.
For more on that, see
[Doxygen brief descriptions for model symbols](#doxygen-brief-descriptions-for-model-symbols).

`omc` transforms burned-in parameter values to C++ initializers in the output file
`MODEL/ompp/src/om_fixed_parms.cpp`.
The `CODE OUTPUT` table does not count this file or its contents.

[[back to topic contents]](#topic-contents)

### Model input

The `MODEL INPUT` table provides summary information about the model's input parameters.
It reports counts of parameters and counts of parameter cells.


`MODEL_INPUT` classifies parameters into 4 categories:
* Visible parameters, which are immediately available  in the UI
* Hidden parameters, which are are presentable in the UI if the user clicks a reveal button.
* Burned-in parameters, which have fixed values and are absent from the model database and UI.
A parameter is burned into the model executable if it is located in the `Fixed` folder,
or if it was removed from the model DB and UI by a `suppress_parameters` or `retain_parameters` statement.
* Derived parameters, which are computed by model-specific code during the initialization of a run.

Here's the `MODEL INPUT` table for `RiskPaths`:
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
The table shows that `RiskPaths` presents a highly simplified UI to users by hiding all but 2 parameters.
The 2 visible parameters contain 18 values (they are arrays).
The remaining parameters are hidden but can be examined and edited by users by revealing them in the UI.
This design reflects that `RiskPaths` was used as a hands-on simple example in a demography course.

[[back to topic contents]](#topic-contents)

### Model output

The `MODEL OUTPUT` table provides summary information about the model's output tables.
It reports counts of tables and counts of table cells.

`MODEL_OUTPUT` classifies tables in two ways:

* Entity tables are declared in model-specific syntactic islands.
They are computed dynamically during a run.
* Derived tables are computed by model=specific C++ code after the simulation phase completes..


* Visible tables are immediately available in the UI after a run completes.
* Hidden tables  are presentable in the UI after the user clicks a reveal button.

Here's the `MODEL OUTPUT` table for `RiskPaths`:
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
| Both          |       |          |
|   Visible     |     2 |      205 |
|   Hidden      |     5 |      148 |
+---------------+-------+----------+
| Total         |     7 |      353 |
+---------------+-------+----------+
Note: Cells includes margins and expression dimension.
```

For didactic purposes, `RiskPaths` shows only 2 key tables in the UI when a run completes.
However, all tables can be revealed and explored in the UI.
No derived tables were required in the `RiskPaths` design,
so those counts are zero in the report.

[[back to topic contents]](#topic-contents)

### Selected objects

Content to follow.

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

Content to follow.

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