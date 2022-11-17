[Home](home) > [Model Development Topics](Model-Development-Topics) > **Model Documentation**

This topic describes how to incorporate documentation into model code,
and how to use that documentation in an IDE or as doxygen-generated HTML content.

#### Related topics
* [Model Code](model-code)
* [Model Code - Hiding syntactic islands](model-code#hiding-syntactic-islands)

#### Topic contents
* [Introduction and outline](#introduction-and-outline) 

### Introduction and outline

Model documentation has two different audiences: model developers and model users.

Model developers use model documentation to navigate and understand the model's code.
They can access model documentation through an IDE like Visual Studio, through stand-alone developer documentation, or directly from the model source code.

Model users use model documentation to understand how the model works, and more specifically the meaning and proper use of the model's input parameters and output tables.
They access model documentation through the model UI or through stand-alone user documentation.

Model documentation has several possible sources:
* Authored documents for developers,
* Authored documents for users,
* Symbol descriptions in model source code LABEL and NOTE statements.
* Relationships among symbols from model code.

[[back to topic contents]](#topic-contents)

### About markdown

For an overview of basic markdown syntax with examples, please see 

[Markdown Basic Syntax](https://www.markdownguide.org/basic-syntax/)

### Modgen NOTE syntax

Modgen provides some format control for NOTE statements, as described in the Modgen Developerès Guide, pg. 

The Modgen Developer’s Guide section “Formatting of symbol notes” on page 217 describes the Modgen NOTE syntax. 



