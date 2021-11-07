[Home](home) > [Model Development Topics](Model-Development-Topics) > **Population Size and Scaling**

This topic describes ways a model can specify the size of the simulation population, the size of the real-world population represented by the simulation population, and the scaling of table results to the size of the real-world population.

#### Related topics
* [Use Modules](Use-Modules): The `use` statement and supplied library of `use` framework modules

#### Topic contents
* [Introduction](#introduction) 

### Introduction

The following concepts are used in this topic.

Term                           | Explanation
------------------------------ | ----------
run                            | An execution of a model.  A run can consist of one or more independent replicates or subs.
sub/subsample/replicate/member | Synonyms denoting each of the independent simulations which together constitute a run.
case                           | An independent, isolated entity or small collection of related entities such as a family or clan.
case-based model               | A model which simulates, in each replicate, a population of independent, non-interacting cases.
time-based                     | A model which simulates, in each replicate, a population of interacting entities.
simulation population          | The population of entities in a model simulation.
real population                | The real-world population represented by a simulation population.
`use` module                   | A code module supplied with OpenM++ which implements underlying functionality for a model.







[[back to topic contents]](#topic-contents)

