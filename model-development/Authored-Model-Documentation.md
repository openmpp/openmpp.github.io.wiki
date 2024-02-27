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
It is an optional component, and becomes active when appropriately-named content files are present in the model `doc` sub-directory. 

Examples use the `RiskPaths` model which is included in OpenM++ distributions.

[[back to topic contents]](#topic-contents)

### Annotated walk-through

Autonomous authored model documentation is best understood by exploring it interactively. 
To do so, open the `RiskPaths` project, build, run, and click the 'book' icon. 
Or, open the file `RiskPaths/.../bin/doc/RiskPaths.doc.EN.html` directly after building `RiskPaths`.

This subtopic walks through the autonomous authored documentation of `RiskPaths`, topic by topic, using a series of screenshots. 
After each screenshot selected features are explained using the associated content files in the `RiskPaths/doc` sub-directory.

The annotated walk-through contains the following sections. 
The aspects discussed in the annotation of each RiskPaths topic are listed after each topic.

* [Topic walk-through #1: RiskPaths Home](#topic-walk-through-1-riskpaths-home)
  - [home topic](#walk-through-1-home-topic)
  - [external link](#walk-through-1-external-link)
  - [heading](#walk-through-1-heading-and-link-to-symbol-reference)
  - [link to Symbol Reference](#walk-through-1-heading-and-link-to-symbol-reference)
  - [block indent](#walk-through-1-link-to-navigation-aids)
  - [link to navigation aids](#walk-through-1-link-to-navigation-aids)
  - [link to authored topic](#walk-through-1-link-to-authored-topic)
  - [link to downloadable content](#walk-through-1-link-to-downloadable-content)
  - [links for navigation](#walk-through-1-links-for-navigation)
* [Topic walk-through #2: RiskPaths Introduction](#topic-walk-through-2-riskpaths-introduction)
  - internal link - navigation controls (Home, Next)
* [Topic walk-through #3: RiskPaths General Description (top)](#topic-walk-through-3-riskpaths-general-description-top)
  - bulleted list
* [Topic walk-through #4: RiskPaths General Description (bottom)](#topic-walk-through-4-riskpaths-general-description-bottom)
  - internal link - navigation controls (Home, Prev, Next)
* [Topic walk-through #5: RiskPaths First pregnancy](#topic-walk-through-5-riskpaths-first-pregnancy)
  - table
* [Topic walk-through #6: Acceuil : RiskPaths](#topic-walk-through-6-riskpaths-acceuil--riskpaths)
  - translation

#### Topic walk-through #1: RiskPaths Home

Features discussed in Topic walk-through #1:
  - [home topic](#walk-through-1-home-topic)
  - [external link](#walk-through-1-external-link)
  - [heading](#walk-through-1-heading-and-link-to-symbol-reference)
  - [link to Symbol Reference](#walk-through-1-heading-and-link-to-symbol-reference)
  - [block indent](#walk-through-1-link-to-navigation-aids)
  - [link to navigation aids](#walk-through-1-link-to-navigation-aids)
  - [link to authored topic](#walk-through-1-link-to-authored-topic)
  - [link to downloadable content](#walk-through-1-link-to-downloadable-content)
  - [links for navigation](#walk-through-1-links-for-navigation)

![RiskPaths Home](./images/model_development/authored-model-documentation_1_2024-02-26.png "RiskPaths Home")


##### Walk-through #1: home topic

This topic is the Home topic of the model documentation of `RiskPaths`, 
which is the topic displayed when a user clicks the 'book' icon in the model selection page or on the title bar at the top of the UI.
The content file for the Home topic in the model `doc` directory must be named `Home` to be recognized as such. 
For `RiskPaths`, the English-language file is `RiskPaths/doc/Home.EN.md`. 
The language code in the filename is required, as is the `.md` markdown filename extension.

[[back to walk-through #1]](#topic-walk-through-1-riskpaths-home)  
[[back to annotated walk-through]](#annotated-walk-through)  
[[back to topic contents]](#topic-contents)  

##### Walk-through #1: External link

The first paragraph contains three external links. 
The third renders as `OpenM++ wiki documentation` with hyperlink highlighting and mouse-over behaviour.
Here's the associated markdown source from `RiskPaths/doc/Home.EN.md`:

```md
The 
[OpenM++ wiki documentation](https://github.com/openmpp/openmpp.github.io/wiki) 
uses RiskPaths extensively in examples.
```

The text in brackets is displayed as the link, 
and the target of the link follows immediately after in parentheses.

[[back to walk-through #1]](#topic-walk-through-1-riskpaths-home)  
[[back to annotated walk-through]](#annotated-walk-through)  
[[back to topic contents]](#topic-contents)  

##### Walk-through #1: Heading and link to Symbol Reference

Immediately below the first paragraph is the heading `Symbol Reference`, 
which is not only a heading but also an internal link to a topic elsewhere in the `RiskPaths` model documentation.

Here's the associated source in `RiskPaths/doc/Home.EN.md`:

```md
#### [Symbol Reference](#symbol-reference)
```

The 4 leading `#` characters indicate a level-4 heading. 
The internal link which follows displays as `Symbol Reference`, 
followed by the target of the link in parentheses.
Note that the target of the internal link contains no protocol or path, and starts with the `#` character, 
followed by the topic name. 
The target of the internal link is the special topic `symbol-reference`, 
which is the main page of the Symbol Reference for the model.
It's generally a good idea to include a link to the Symbol Reference 
in the Home page of autonomous authored documentation 
so that it's only one click away for users.

[[back to walk-through #1]](#topic-walk-through-1-riskpaths-home)  
[[back to annotated walk-through]](#annotated-walk-through)  
[[back to topic contents]](#topic-contents)  

##### Walk-through #1: Link to navigation aids

The immediately following paragraph starting with `Cross-referenced information...` is block-indented with respect to the `Symbol Reference` heading, using a leading `>` character.
Here's the associated markdown:

```md
#### [Symbol Reference](#symbol-reference)
> Cross-referenced information about the symbols of Riskpaths, including its 
[parameters](#parameter-hierarchy), 
[tables](#table-hierarchy), 
and 
[enumerations](#enumerations-alphabetic).
```

That extract illustrates internal links to the three main navigation aids in the Symbol Reference. 
Those links were included to make Symbol Reference navigation aids only one click away for a returning user.

[[back to walk-through #1]](#topic-walk-through-1-riskpaths-home)  
[[back to annotated walk-through]](#annotated-walk-through)  
[[back to topic contents]](#topic-contents)  

##### Walk-through #1: Link to authored topic

Moving down the page, the next heading `Introduction` is an internal link to a different topic in the autonomous authored documentation.
Here's the associated markdown source, 
again from `RiskPaths/doc/Home.EN.md`:

```md
#### [Introduction](#001-Introduction)
```

The topic name is `001-Introduction`. 
That internal topic name was created when the OpenM++ compiler processed documentation files in the `RiskPaths/doc` directory. 
The `doc` directory contained the file `001-Introduction.EN.md`. 
That file has the extension `.EN.md`, 
which the OpenM++ compiler recognized as the English-language markdown content for an internal topic to be named `001-Introduction`.
The [next screenshot](#walk-through-introduction) shows that topic.

Two other headings `Model Substance` and `Model Implementation` follow to serve as a clickable table of contents to the authored `RiskPaths` documentation.

[[back to walk-through #1]](#topic-walk-through-1-riskpaths-home)  
[[back to annotated walk-through]](#annotated-walk-through)  
[[back to topic contents]](#topic-contents)  

##### Walk-through #1: Link to downloadable content

Towards the bottom of the page is a section `Additional Resources', whose markdown source is:

```md
#### Additional resources

> A discussion of microsimulation by the author of RiskPaths, Martin Spielauer, c. 2008, in PDF format:

* [Chapter 1: What is Dynamic Social Science Microsimulation?](chap1-eng.pdf)
* [Chapter 2: Microsimulation Approaches](chap2-eng.pdf)
* [Chapter 3: Exploring the Model RiskPaths](chap3-eng.pdf)
* [Chapter 4: RiskPaths from the Model Developer's View](chap4-eng.pdf)

This documentation is based on extracts from chapters 3 and 4.
```

Notice that the target of the 4 links have no protocol or path, 
and *do not* start with the `#` character. 
These links are to downloadable copies of `.pdf` files whose originals are located in the `RiskPaths/doc` directory. 
They were copied during documentation build to a location suitable for subsequent download by a model user. 
For example, a copy of the file `RiskPaths/doc/chap1-eng.pdf` can be downloaded by a model user by clicking on the link 
`[Chapter 1: What is Dynamic Social Science Microsimulation?](chap1-eng.pdf)` in model documentation.
This can be a convenient way to make stand-alone `.pdf` documents available for download from the model UI, without needing to stage the file to a web site.

[[back to walk-through #1]](#topic-walk-through-1-riskpaths-home)  
[[back to annotated walk-through]](#annotated-walk-through)  
[[back to topic contents]](#topic-contents)  

##### Walk-through #1: Links for navigation

At the bottom of the page is a single link to move to the next authored topic.
The markdown source is:
```md
[[Next >>](#001-Introduction)]
```

The page navigation links are displayed with enclosing brackets as a visual aid, 
so the entire link is enclosed in brackets in the markdown source. 
The next authored topic in `RiskPaths` is `Introduction`, 
whose screenshot is below.

[[back to walk-through #1]](#topic-walk-through-1-riskpaths-home)  
[[back to annotated walk-through]](#annotated-walk-through)  
[[back to topic contents]](#topic-contents)  

#### Topic walk-through #2: RiskPaths Introduction

![RiskPaths Introduction](./images/model_development/authored-model-documentation_2_2024-02-26.png "RiskPaths Introduction")

content to follow.

[[back to annotated walk-through]](#annotated-walk-through)  
[[back to topic contents]](#topic-contents)  

#### Topic walk-through #3: RiskPaths General Description (top)

![RiskPaths General Description (top)](./images/model_development/authored-model-documentation_3_2024-02-26.png "RiskPaths General Description (top)")

content to follow.

[[back to annotated walk-through]](#annotated-walk-through)  
[[back to topic contents]](#topic-contents)  

#### Topic walk-through #4: RiskPaths General Description (bottom)

![General Description (bottom)](./images/model_development/authored-model-documentation_4_2024-02-26.png "General Description (bottom)")

content to follow.

[[back to annotated walk-through]](#annotated-walk-through)  
[[back to topic contents]](#topic-contents)  

#### Topic walk-through #5: RiskPaths First pregnancy

![RiskPaths First pregnancy](./images/model_development/authored-model-documentation_5_2024-02-26.png "RiskPaths First pregnancy")

content to follow.

[[back to annotated walk-through]](#annotated-walk-through)  
[[back to topic contents]](#topic-contents)  

#### Topic walk-through #6: Acceuil : RiskPaths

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

