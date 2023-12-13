[Home](home) > [Model Development Topics](Model-Development-Topics) > **Generated Model Documentation**

This topic describes how to generate stand-alone human-readable reference documentation for a model
using the OpenM++ compiler.

#### Related topics
* [Model Documentation](Model-Documentation): Authoring, incorporating and using model documentation

#### Topic contents
* [Introduction and outline](#introduction-and-outline) 
* [Generating model documentation](#generating-model-documentation)
* [Structure of generated model documentation](#structure-of-generated-model-documentation)

### Introduction and outline

Human language labels and notes for model symbols can be supplied by a model developer to the OpenM++ compiler,
as described in 
[Model Documentation](Model-Documentation).
These labels and notes are published as metadata when a model is built.
They are used extensively by the OpenM++ UI to present a human-readable interface in a model's supported languages.
That same information, combined with other metadata,
can be formatted and published by the OpenM++ compiler as stand-alone reference documentation when the model is built.

This topic first describes how to tell the OpenM++ compiler to produce stand-alone human-readable reference documentation,
and where the output is located.
This is followed by a description of how the generated output is organized, using `RiskPaths` as an example.

[[back to topic contents]](#topic-contents)

### Generating model documentation

By default, the OpenM++ compiler does not produce stand-alone documentation.
The command line option `-Omc.ModelDoc` or the corresponding `ini` option can be used to turn it on.

In Visual Studio, the Model project OpenM++ property page contains a selectable option to activate it:

![Model property page in Visual Studio](./images/model_development/generated_model_documentation_model_property_page_2023-12-13.png "Model property page in Visual Studio")

The generated stand-alone documentation,
in each of the model's supported languages,
is written to files in the folder...

[[back to topic contents]](#topic-contents)

### Structure of generated model documentation

Content to follow.

[[back to topic contents]](#topic-contents)
