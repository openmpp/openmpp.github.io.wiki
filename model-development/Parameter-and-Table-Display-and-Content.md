[Home](home) > [Model Development Topics](Model-Development-Topics) > **Parameter and Table Display and Content**

This topic describes how to control the display and presence of parameters and tables using statements in model code.

#### Related topics
* [OpenM++ User Interface](ompp-ui-user-interface)
* [Model Code](model-code)

#### Topic contents
* [Parameter groups](#parameter-groups) Creating a hierarchical display of parameters
* [Table groups](#table-groups) Creating a hierarchical display of tables
* [Dual interface](#dual-interface) Creating a dual user interface with a simplified and detailed view
* [Model trim down](#model-trim-down) Creating a trimmed down model by removing parameters and tables
* [Derived parameters as tables](#derived-parameters-as-tables) Output derived parameters as tables

### Parameter groups

A parameter group is a named, ordered list of input parameters and other parameter groups.
Parameter groups can be used to organize the input parameters of a model into a hierarchical structure for display and navigation in the model UI.  A parameter or parameter group can be a component of zero, one, or more than one parameter groups.

In the hierarchical display of parameters in the model UI, parameters and parameter groups which are not part of any other parameter group are displayed at the root level in lexicographical order by name.

Parameter groups are also used to identify groups of parameters in other model code statements such as `hide` or `parameters_retain`.

The following example declares a parameter group named `PG12_SchoolOneFate` which consists of the model input parameter `Educ1Model` followed by three other parameter groups.

```cpp
parameter_group PG12_SchoolOneFate  //EN Primary School 
{
    Educ1Model,
    PG10_SchoolOneFateBase,
    PG11_SchoolOneFateRefined,
    PG10_ShoolOneTracking
};
```

[[back to topic contents]](#topic-contents)


### Table groups

Table groups are very similar to [Parameter groups](#parameter-groups).
They are used to display a model's tables in a hierarchy in the model UI.
A table or table group can be a component of zero, one, or more than one table groups.

In the hierarchical display of tables in the model UI, tables and table groups which are not part of any other table group are displayed at the root level in lexicographical order by name.

Table groups are also used to identify groups of tables in other model code statements such as `hide` or `tables_retain`.

Table groups can be used for run-time table selection using model options `Tables.Retain` or `Tables.Suppress`.

The following example declares a table group named `TG04_Education` which consists of three other table groups.

```code
table_group TG04_Education //EN Education
{
    TG04_Preschool,
    TG04_Primary,
    TG04_Secondary
};
```

[[back to topic contents]](#topic-contents)

### Dual interface

The OpenM++ UI can present either a simplified or a detailed model interface to the user, and the user can switch between the two dynamically in the UI by tapping a button.  The simplified interface can contain fewer parameters and tables than the detailed interface and is specified in model code.  Which parameters and tables are displayed in each interface is specified in model source code using one or more `hide` or `show` statements.  A model can contain either `hide` statements or `show` statements, but not both.  If a model contains no `hide` or `show` statements, it has a single interface and the button to choose the simplified or detailed interface is absent from the UI.  If a model has both interfaces, the simplified interface is displayed by default.

The `hide` statement syntax is like:

```cpp
hide P02_Fertility, TG01_Life_Tables;
```

The arguments to `hide` can be the names of tables, parameters, or groups.

The `show` statement has the same syntax.  The `show` statement hides all parameters, tables, and groups except those listed as arguments to `show` statements.

`hide` and `show` do not change which parameters or tables are present in the model.  They should not be confused with suppress or retain statements whioh remove parameters or tables from the model itself when it is built: `parameters_retain`, `parameters_suppress`, `tables_retain`, `tables_suppress`.

`hide` and `show` should also not be confused with the run-time model options `Tables.Suppress` and `Tables.Retain` which specify a subset of tables for a model run.

*Modgen-specific*: The Modgen `hide` syntax which surrounds arguments in parentheses is also supported.  Modgen `hide` functionality is similar but not equivalent to ompp `hide` functionality.  Modgen `hide` of a table suppresses it from the model, and is similar to the ompp `tables_suppress` statement.  Modgen `hide` of a parameter does not remove it, but instructs the UI to not display it.

[[back to topic contents]](#topic-contents)

### Model trim down

Content to follow.

`parameters_suppress`

`parameters_retain`

`tables_suppress`

`tables_retain`

[[back to topic contents]](#topic-contents)

### Derived parameters as tables

Content to follow.  Not yet implemented.

`parameters_to_tables`

[[back to topic contents]](#topic-contents)