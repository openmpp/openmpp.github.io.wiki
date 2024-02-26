[Home](home) > [Model Development Topics](Model-Development-Topics) > **Authored Model Documentation**

 How to organize, write, and incorporate the autonomous authored component of model documentation.
 
**This topic is under construction and/or revision.**

#### Related topics
* [Model Documentation](Model-Documentation): Home topic on model documentation
* [Generated Model Documentation](Generated-Model-Documentation): The Symbol Reference component of model documentation
* [Model Languages](Model-Languages): The human languages supported by a model
* [Model Symbols](Model-Symbols): Symbols in model code and in the user interface
* [Symbol Labels and Notes](Symbol-Labels-and-Notes): Human-language labels and notes for model symbols

#### Topic contents
* [Introduction and outline](#introduction-and-outline) 
* [Annotated walk-through](#annotated-walk-through) 
* [Organizing content](#organizing-content) 
* [Writing content](#writing-content) 

### Introduction and outline

Autonomous authored model documentation is one of the two components of model documentation, 
the other being the generated [Symbol Reference](Generated-Model-Documentation). 
It is an optional component, and becomes active when associated content files are present in the model `doc` sub-directory. 

Examples use the `RiskPaths` model which is included in OpenM++ distributions.


[[back to topic contents]](#topic-contents)

### Annotated walk-through

Autonomous authored model documentation is best understood by exploring it interactively. 
To do so, open the `RiskPaths` project, build, run, and click the 'book' icon. 

This subtopic has the following sections:

* [Walk-through: Home topic](#walk-through-home-topic)
  - external link
  - internal link - Symbol Reference
  - internal link - Symbol Reference navigation aid
  - block indent
  - internal link - Authored topic
  - downloadable content
  - internal link - navigation controls (Next)
* [Walk-through: Introduction](#walk-through-introduction)
  - internal link - navigation controls (Home, Next)
* [Walk-through: General Description (top)](#walk-through-general-description-top)
  - bulleted list
* [Walk-through: General Description (bottom)](#walk-through-general-description-bottom)
  - internal link - navigation controls (Home, Prev, Next)
* [Walk-through: First pregnancy](#walk-through-first-pregnancy)
  - table
* [Walk-through: Acceuil : RiskPaths](#walk-through-acceuil--riskpaths)
  - translation

#### Walk-through: Home topic

The browser should look like the following:

![RiskPaths Home](./images/model_development/authored-model-documentation_1_2024-02-26.png "RiskPaths Home")

content to follow.

[[back to annotated walk-through]](#annotated-walk-through)  
[[back to topic contents]](#topic-contents)  

#### Walk-through: Introduction

![RiskPaths Introduction](./images/model_development/authored-model-documentation_2_2024-02-26.png "RiskPaths Introduction")

content to follow.

[[back to annotated walk-through]](#annotated-walk-through)  
[[back to topic contents]](#topic-contents)  

#### Walk-through: General Description (top)

![RiskPaths General Description (top)](./images/model_development/authored-model-documentation_3_2024-02-26.png "RiskPaths General Description (top)")

content to follow.

[[back to annotated walk-through]](#annotated-walk-through)  
[[back to topic contents]](#topic-contents)  

#### Walk-through: General Description (bottom)

![General Description (bottom)](./images/model_development/authored-model-documentation_4_2024-02-26.png "General Description (bottom)")

content to follow.

[[back to annotated walk-through]](#annotated-walk-through)  
[[back to topic contents]](#topic-contents)  

#### Walk-through: First pregnancy

![RiskPaths First pregnancy](./images/model_development/authored-model-documentation_5_2024-02-26.png "RiskPaths First pregnancy")

content to follow.

[[back to annotated walk-through]](#annotated-walk-through)  
[[back to topic contents]](#topic-contents)  

#### Walk-through: Acceuil : RiskPaths

![RiskPaths Acceuil](./images/model_development/authored-model-documentation_6_2024-02-26.png "RiskPaths Acceuil")

content to follow.

[[back to annotated walk-through]](#annotated-walk-through)  
[[back to topic contents]](#topic-contents)  

### Organizing content

The 

A topic in autonomous authored documentation is a `.md` markdown file in the model's `doc` sub-directory (the topic name / link target is the stem of the filename of the corresponding `.md` markdown file). 
If present, the `Home` authored document becomes the main (first) topic of model documentation. 
Other autonomous authored topics follow in lexicographic order by topic name (same order as filename).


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

