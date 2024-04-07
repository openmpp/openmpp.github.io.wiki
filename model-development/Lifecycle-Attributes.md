[Home](home) > [Model Development Topics](Model-Development-Topics) > **Lifecycle Attributes**

An entity can optionally include a pair of related built-in attributes, 
`lifecycle_event` and `lifecycle_counter`, 
which can be used to probe events in the entity.

#### Related topics
* [Model Code](model-code)

#### Topic contents
* [Introduction and outline](#introduction-and-outline) 

### Introduction and outline

Content to follow.

### Activating lifecycle attributes

The lifecycle attributes are not present by default. 
They can be created for a specific kind of entity using an option like:

```
options lifecycle_attributes = Person;
```

assuming that the model declares the `Person` entity. 
This statement causes the OpenM++ compiler to create, 
for the `Person` entity, 
the built-in attributes `lifecycle_event` and `lifecycle_counter`, 
and the supporting built-in classification `LIFECYCLE_Person`.

Lifecycle attributes are activated on an entity by entity basis.
For example, 
assuming that the model also contains the `Ticker` entity, 
lifecycle attributes would be enabled for `Ticker` entities by a second option statement

```
options lifecycle_attributes = Ticker;
```

This statement would cause OpenM++ compiler to create, 
for the `Ticker` entity, 
the built-in attributes `lifecycle_event` and `lifecycle_counter`, 
and the supporting built-in classification `LIFECYCLE_Ticker`.


[[back to topic contents]](#topic-contents)
