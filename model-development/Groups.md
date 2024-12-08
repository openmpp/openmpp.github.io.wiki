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

More content to follow here.

[[back to topic contents]](#topic-contents)

