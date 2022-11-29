[Home](home) > [Model Development Topics](Model-Development-Topics) > **Model Documentation**

This topic describes how to incorporate documentation into model code,
and how to use that documentation in an IDE or as doxygen-generated HTML content.
Portions of this topic are **UNDER CONSTRUCTION**.

#### Related topics
* [Model Code](model-code)
* [Model Code - Hiding syntactic islands](model-code#hiding-syntactic-islands)

#### Topic contents
* [Introduction and outline](#introduction-and-outline) 
* [Symbol documentation in model code](#symbol-documentation-in-model-code) 

### Introduction and outline

Model documentation has two different audiences: model developers and model users.

Model developers use model documentation to navigate and understand the model's code.
They can access model documentation through an IDE like Visual Studio, through stand-alone developer documentation, or directly from the model source code.

Model users use model documentation to understand how the model works, and more specifically the meaning and proper use of the model's input parameters and output tables.
They access model documentation through the model UI or through stand-alone user documentation.

This topic describes 

Model documentation has several possible sources:
* Authored documents for developers,
* Authored documents for users,
* Symbol descriptions in model source code `LABEL` and `NOTE` statements,
* Model code.

[[back to topic contents]](#topic-contents)

### Symbol documentation in model code

This subtopic describes how to spcify human-readable documentation of model symbols in model code.
It contains the following sections:

* [The `languages` statement](#the-languages-statement) 
* [Symbol labels](#symbol-labels) 
* [Symbol notes](#symbol-notes) 

[[back to topic contents]](#topic-contents)

#### The `languages` statement

Each human language supported by a model has an associated _language code_ given in the `languages` statement, for example

```cpp
languages
{
    EN, // English
    FR  // Français
};
```

In this example, the model supports two languages with codes `EN` and `FR`.
The first language listed in the `languages` statement is the _default language_ of the model, which in this example is `EN`.

[[back to symbol documentation in model code]](#symbol-documentation-in-model-code)
[[back to topic contents]](#topic-contents)

#### Symbol labels

A model symbol is declared in a syntactic island in model code.
A model symbol can have a _label_ for each human language supported by the model.
A symbol label can be provided where the symbol is declared, for example

```cpp
actor Person 
{
    //EN Union counter
    int unions = {0};	
...
```

In this example, a label is provided for the symbol `unions` by a comment on the immediately preceding line of source code.
A label can also be provided on the same line as the declaration in a trailing comment.

A symbol label can also be provided in a `LABEL' comment in model code, for example

```cpp
//LABEL ( Person.unions, FR ) Compteur d’unions
```

This example provides the label for the `unions` attribute in the `Person` entity for the human language `FR`.

Sometimes a model code construct with no name can have an associated label.
For example the table declaration

```cpp
table Person T01_LifeExpectancy //EN Life Expectancy
{
    {
        unit,           //EN Total simulated cases
        duration(),     //EN Total duration
        duration()/unit //EN Life expectancy decimals=3
    }
};
``` 

specifies a label for each of the the three table expressions in the table declaration.

[[back to symbol documentation in model code]](#symbol-documentation-in-model-code)
[[back to topic contents]](#topic-contents)

#### Symbol notes

A model symbol can have an associated descriptive _note_, which is given by a `NOTE` comment in model code.  For example

```cpp
/*NOTE(Person.FirstPregEvent, EN)
    The first pregnancy event. This is the main event of analysis and
    censors all future union events.
*/
```

provides a note in the human language `EN` for the event `FirstPregEvent` in the `Person` entity.

The text of a note can contain formatting indicators which control how the text is rendered.
The OpenM++ UI recognizes markdown formatting indicators in a note when it displays it in the UI.
For an overview of basic markdown syntax with examples, please see 
[Markdown Basic Syntax](https://www.markdownguide.org/basic-syntax/)

Modgen formatting indicators in notes are described in the Modgen Developer’s Guide in section “Formatting of symbol notes” on page 217.
By default, the OpenM++ compiler identifies and converts Modgen formatting indicators to equivalent markdown indicators when it encounters a note in model code.

If a model uses markdown exclusively in notes, disable this conversion with the following statement:

```cpp
options convert_modgen_note_syntax = off;
```

[[back to symbol documentation in model code]](#symbol-documentation-in-model-code)
[[back to topic contents]](#topic-contents)




