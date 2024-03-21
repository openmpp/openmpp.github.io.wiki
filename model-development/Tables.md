[Home](home) > [Model Development Topics](Model-Development-Topics) > **Tables**

**This topic is under construction and/or revision.**

Topic summary, two sentences max.

#### Related topics
* [Entity Tables](Entity-Tables): Entity tables
* [Derived Tables](Derived-Tables): Derived tables
* [Model Output Expressions](Model-Output-Expressions): Model Output Expressions

#### Topic contents
* [Introduction and outline](#introduction-and-outline) 

### Introduction and outline

Content to follow.

[[back to topic contents]](#topic-contents)

### Run level results

OpenM++ computes the run-level value of a table cell by aggregating the values of the table cell over the subs/replicates/members of the run. 
The aggregation method depends on the kind of model (case-based or time-based), 
the value of the measures_method option, 
the kind of table (entity or derived), 
and for entity tables the measure statistic (count, sum, etc.).

[[back to topic contents]](#topic-contents)

### Overriding the aggregation method

The aggregation method can be specified explicitly for a table measure by providing an expression illustrated by the following example:

```cpp
//EXPR T00_Test.E0 OM_SUM(acc1) / OM_DIV_BY(acc2)
```

The syntax has three parts:
1. The introductory `//EXPR` single-line comment
2. The two-part name of a table measure (see 
3. The expression used to compute the run-level value for that measure.

Here's the declaration of the derived table used in the above example:

```cpp
derived_table T00_Test
{
    {
        E0,  //EN quotient
        E1,  //EN numerator
        E2   //EN denominator
    }
};
```

This table has no enumeration dimensions.
The measure dimension has 3 values, `E0`, `E1`, and `E2`.
As with all derived tables, 
each measure has an implicit associated 'fake' accumulator which for this table are named `acc0`, `acc1`, and `acc2`.

For this example, model code populates the cells mechanically for each sub: 
* The cell `E1` is always set to `1.0`.
* The cell `E2` is set to the number of the sub `{0,1,2, ...}`.
* The cell `E3` is set to the quotient `E1 / E2`.

Here are the values of this table for each sub if a 2-sub run:


      | `E0`    | `E1`      | `E2`
------|---------|-----------|-----------
      | `acc0`  | `acc1`    | `acc2`
 Sub  | quotient| numerator | denominator
0     | 1.0     |  1.0      | 1.0
1     | 0.5     |  1.0      | 2.0

<details>
<summary>Here's the model code which does that</summary>

```cpp
void UserTables()
{
    auto n = GetUserTableSubSample();
    double numerator = 1.0;
    double denominator = n + 1;
    double quotient = numerator / denominator;
    SetTableValue("T00_Test.E0", quotient);
    SetTableValue("T00_Test.E1", numerator);
    SetTableValue("T00_Test.E2", denominator);
}
```
</details>

The run-level table result is normally calculated using the `OM_AVG()` aggregation function:

 Sub  | E0      | E1        | E2
------|---------|-----------|-----------
      | `acc0`  | `acc1`    | `acc2`
      | quotient| numerator | denominator
0     | 1.0     |  1.0      | 1.0
1     | 0.5     |  1.0      | 2.0
run formula   | `OM_AVG(acc0)` | `OM_AVG(acc1)` | `OM_AVG(acc2)`
run value     | 0.75 | 1.0 | 1.5

With the override formula

```
//EXPR T00_Test.E0 OM_SUM(acc1) / OM_DIV_BY(acc2)
```

The calculation becomes

 Sub  | E0      | E1        | E2
------|---------|-----------|-----------
      | `acc0`  | `acc1`    | `acc2`
      | quotient| numerator | denominator
0     | 1.0     |  1.0      | 1.0
1     | 0.5     |  1.0      | 2.0
run formula   | `OM_SUM(acc1) / OM_DIV_BY(acc2)` | `OM_AVG(acc1)` | `OM_AVG(acc2)`
run value     | 0.66666 | 1.0 | 1.5

[[back to topic contents]](#topic-contents)

