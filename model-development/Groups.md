[Home](home) > [Model Development Topics](Model-Development-Topics) > **Groups**

Groups are hierarchical collections of parameters, tables and attributes declared in model code.

#### Related topics
* [OpenM++ User Interface](ompp-ui-user-interface)
* [Model Code](model-code)

#### Topic contents
* [Parameter groups](#parameter-groups) Organizing parameters
* [Table groups](#table-groups) Organizing tables
* [Attribute groups](#attribute-groups) Organizing entity attributes

### Parameter groups

A parameter group is a named, ordered list of parameters and other parameter groups, e.g.

```cpp
parameter_group PG12_SchoolOneFate  //EN Primary School 
{
    Educ1Model,
    PG10_SchoolOneFateBase,
    PG11_SchoolOneFateRefined,
    PG10_ShoolOneTracking
};
```

Parameter groups are described in a wiki subtopic
[here](Parameter-and-Table-Display-and-Content#parameter-groups)
.

[[back to topic contents]](#topic-contents)

### Table groups

A table group is a named, ordered list of tables and other table groups, e.g.

```cpp
table_group TG04_Education //EN Education
{
    TG04_Preschool,
    TG04_Primary,
    TG04_Secondary
};
```

Table groups are described in a wiki subtopic
[here](Parameter-and-Table-Display-and-Content#table-groups)
.

[[back to topic contents]](#topic-contents)

### Attribute groups

An attribute group is a named, ordered list of attributes of a specified kind of entity, and other attribute groups.

The following is an example of an attribute group declaration for the `RiskPaths` model:

```cpp
attribute_group Person AG02_Unions  //EN Union-related attributes
{
    dissolution_duration,
    in_union,
    union_duration,
    union_period2_change,
    union_status,
    unions
};
```

The name of a model code module, quoted, can also be an element of an attribute group.
It will be expanded into a list of all the attributes of the specified kind declared in the module,
in lexicographical order.
For example, the following attribute group

```cpp
attribute_group Person AG03_Unions  //EN Union-related attributes
{
    "Unions.mpp"
};
```

has exactly the same attributes, and in the same order, as the attribute group `AG02_UnionAttributes` shown earlier.

Attribute groups can be used to specify attributes in an `ini` file or a command-line option, e.g.

```ini
[Microdata]
ToCsv = yes
ToDB = yes
Person = CommonAttributes, union_status
```

where the attribute group `CommonAttributes` is declared in model code as

```cpp
attribute_group Person CommonAttributes  //EN Commonly-used attributes
{
    case_id,
    entity_id,
    age
};
```
[[back to topic contents]](#topic-contents)
