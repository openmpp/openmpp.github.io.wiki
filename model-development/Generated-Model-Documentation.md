[Home](home) > [Model Development Topics](Model-Development-Topics) > **Generated Model Documentation**

This topic describes how to generate stand-alone human-readable reference documentation for a model
using the OpenM++ compiler.

**This topic is under construction and/or revision.**

#### Related topics
* [Model Documentation](Model-Documentation): Home topic on model documentation
* [Authored Model Documentation](authored-model-documentation): The autonomous authored component of model documentation 
* [Model Languages](Model-Languages): The human languages supported by a model
* [Model Symbols](Model-Symbols): Symbols in model code and in the user interface
* [Symbol Labels and Notes](Symbol-Labels-and-Notes): Human-language labels and notes for model symbols

#### Topic contents
* [Introduction and outline](#introduction-and-outline) 
* [Customizing the Symbol Reference](#customizing-the-symbol-reference)
* [Structure of generated model documentation](#structure-of-generated-model-documentation)

This topic is under construction.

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

### Customizing the Symbol Reference 

The following table lists each option which can affect the content of the Symbol Reference.

Option                       | Default | Effect if changed from default
-----------------------------|-------|---------------------------------
`symref_developer_edition`   | `off` | Turns on symbols not exposed to users and appends "(Developer Edition)" to title
`symref_unpublished_symbols` | `off` | Turns on unpublished symbols, e.g. those absent due to `parameters_retain` or `tables_retain` in model code.
`symref_main_topic`          | `on`  | Turns off the main topic including navigation aid links
`symref_model_symbol`        | `on`  | Turns off the topic for the unique `model` symbol, if declared in the model
`symref_parameters`          | `on`  | Turns off Parameter topics, parameter alphabetic list, parameter hierarchical list, parameter cross-reference sections in other topics
`symref_tables`              | `on`  | Tables
`symref_enumerations`        | `on`  | Individual enumeration topics, enumeration alphabetic list, enumeration cross-reference sections in other topics
`symref_global_functions`    | `off` | Global function cross-reference sections in other topics
`symref_entity_functions`    | `off` | Entity function cross-reference sections in other topics
`symref_identity_attributes` | `off` | Identity attribute cross-reference sections in other topics
`symref_model_modules`       | `off` | Module topics for `code` modules, module cross-reference sections in other topics
`symref_use_modules`         | `off` | Module topics for `use` modules, module cross-reference sections in other topics


[[back to topic contents]](#topic-contents)

### Structure of generated model documentation

Content to follow.

[[back to topic contents]](#topic-contents)
