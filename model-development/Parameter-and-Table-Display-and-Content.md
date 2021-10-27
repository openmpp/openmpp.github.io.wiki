[Home](home) > [Model Development Topics](Model-Development-Topics) > **Parameter and Table Display and Content**

This topic describes how to control the display and content of parameters and tables using statements in model code.

#### Related topics
* [OpenM++ User Interface](ompp-ui-user-interface)
* [Model Code](model-code)

#### Topic contents
* [Parameter and table groups](#parameter-and-table-groups) Creating a hierarchical display of parameters and tables
* [Dual interface](#dual-interface) Creating a dual user interface with a simplified and detailed view
* [Model trim down](#model-trim-down) Creating a trimmed down model by removing parameters and tables
* [Derived parameters as tables](#derived-parameters-as-tables) Output derived parameters as tables

### Parameter and table groups

Content to follow.

`parameter_group`

`table_group`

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



