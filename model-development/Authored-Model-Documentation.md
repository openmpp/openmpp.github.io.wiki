[Home](home) > [Model Development Topics](Model-Development-Topics) > **Authored Model Documentation**

 How to organize, write, and incorporate the autonomous authored component of model documentation.
 
**This topic is under construction and/or revision.**

#### Related topics
* [Model Documentation](Model-Documentation): Home topic on model documentation
* [Generated Model Documentation](Generated-Model-Documentation): The symbol reference component of model documentation
* [Model Languages](Model-Languages): The human languages supported by a model
* [Model Symbols](Model-Symbols): Symbols in model code and in the user interface
* [Symbol Labels and Notes](Symbol-Labels-and-Notes): Human-language labels and notes for model symbols

#### Topic contents
* [Introduction and outline](#introduction-and-outline) 
* [authored topics](#authored-topics) 
* [symbol reference topics](#symbol-reference-topics) 
* [writing content](#writing-content) 

### Introduction and outline

Examples use the `RiskPaths` model which is included in OpenM++ distributions.

[[back to topic contents]](#topic-contents)

### Authored topics

content to follow.

[[back to topic contents]](#topic-contents)

### Symbol reference topics

content to follow.

[[back to topic contents]](#topic-contents)

### Writing content

This subtopic describes how to compose content for both the autonomous authored component of model documentation, and for symbol notes. 
It contains the following sections:

* [Writing content: markdown](#writing-content-markdown)
* [Writing content: Using `GetLabel()`](#writing-content-using-getlabel)
* [Writing content: Topic links](#writing-content-topic-links)

[[back to topic contents]](#topic-contents)  

#### Writing content: markdown

The text of a note can contain formatting indicators which control how the text is rendered.
The OpenM++ UI recognizes markdown formatting in a note when it displays it in the UI.
For an overview of basic markdown syntax with examples, please see 
[Markdown Basic Syntax](https://www.markdownguide.org/basic-syntax/)

[[back to writing content]](#writing-content)  
[[back to topic contents]](#topic-contents)  

#### Writing content: Using `GetLabel()`

A topic can contain the special embedded construct `GetLabel(SymbolName)`
where `SymbolName` is the name of a model symbol.
The OpenM++ compiler will expand the embedded construct to the label of the named symbol
in each human language version of the note.
For example, in the human language `EN`,
`GetLabel(SimulationCases)` in the body of a Note will expand to
`Number of cases in run (over all members)`.

[[back to writing content]](#writing-content)  
[[back to topic contents]](#topic-contents)  

#### Writing content: Topic links

[Generated model documentation](Generated-Model-Documentation)
contains a topic for each published symbol in a model
which can be the target of a _topic link_ elsewhere in the generated model documentation.
A note can contain topic links.
A topic link follows the markdown conventions commonly used in wikis: `[Text](#SymbolName)`.
The `Text` portion is displayed using link highlighting.
The `SymbolName` portion gives the target of the topic link and is not displayed.

Here's an example:

```
/*NOTE(model, EN)
  A series of OzProj model versions accompany the on-line course "Practical Microsimulation".
...
  Detailed mortality rates are given in the parameter [MortalityRate](#MortalityRate)
  which has label "GetLabel(MortalityRate)"
  and can also be linked from [GetLabel(MortalityRate)](#MortalityRate).
...
*/
``` 
This example contains two topic links.
The text of the first topic link is `MortalityRate`.
The text of the second topic link is the label of `MortalityRate`.
The target of both topic links is the same,
namely the topic for the parameter `MortalityRate` in the generated model documentation.



[[back to writing content]](#writing-content)  
[[back to topic contents]](#topic-contents)  

