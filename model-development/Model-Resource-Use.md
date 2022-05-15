[Home](home) > [Model Development Topics](Model-Development-Topics) > **Model Resource Use**

This topic describes now to activate and interpret information about model resource use in a run.

#### Related topics
* [Model Code](model-code)

#### Topic contents
* [Introduction and Background](#introduction-and-background) 
* [Syntax and Use](#syntax-and-use) How to activate and use
* [Output](#output) Information output to the run log

### Introduction and Background

Content to follow.

[[back to topic contents]](#topic-contents)

### Syntax and Use

By default, gathering and reporting of runtime information is disabled.  To activate it, include the statement

```cpp
options runtime_information = on;
```
in the source code of a model.  A natural place to insert this statement is the module `ompp_framework.ompp`.

[[back to topic contents]](#topic-contents)

### Output

[[back to topic contents]](#topic-contents)

