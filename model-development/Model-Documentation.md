[Home](home) > [Model Development Topics](Model-Development-Topics) > **Model Documentation**

This topic describes how to incorporate documentation into model code,
and how to use that documentation in an IDE or as doxygen-generated HTML content.
Portions of this topic are **UNDER CONSTRUCTION**.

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

This topic describes 

Model documentation has several possible sources:
* Authored documents for developers,
* Authored documents for users,
* Symbol descriptions in model source code `LABEL` and `NOTE` statements,
* Model code.



[[back to topic contents]](#topic-contents)


### Symbol documentation in model code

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

#### Symbol labels

A model symbol is named by a declaration in a syntactic island in model code.
A model symbol can have a _label_ for each human language supported by the model.
A symbol label can be provided where the symbol is declared, for example

```cpp
actor Person 
{
	//EN Union counter
	int unions = {0};	
...
```

In this example, a label is provided for the symbol `unions` by a comment on the immediately preceding lione of source code.  A label can also be provided on the same line as the declaration in a trailing comment.

A symbol label can also be provided in a `LABEL' comment in model source, for example

```cpp
//LABEL ( Person.unions, FR ) Compteur d’unions
```

This example provides the label for the `unions` attribute in the `Person` entity for the human language `FR`.

SOmetimes a model code constructs with no name can have an associated label.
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

#### Symbol notes




### About markdown

For an overview of basic markdown syntax with examples, please see 
[Markdown Basic Syntax](https://www.markdownguide.org/basic-syntax/)

By default, the OpenM++ compiler converts Modgen NOTE syntax in `NOTE` statements to equivalent markdown syntax.
This conversion can be disabled by including the following statement in model code:

```cpp
options convert_modgen_note_syntax = off;
```

### Modgen NOTE syntax

The Modgen Developer’s Guide section “Formatting of symbol notes” on page 217 describes the Modgen NOTE syntax. 

To specify that the content of NOTE statements in model code does not contain Modgen syntax to indicate lists, line breaks, etc., specify
   options convert_modgen_note_syntax = off;

The default (and previous behaviour) is ‘on’, which causes the OpenM++ compiler to convert Modgen syntax identified in a NOTE to the equivalent markdown syntax during parsing of model code.  OpenM++ and external tools recognize markdown syntax in NOTE statements when rendering for display.  Independent of this option, NOTE statements can contain markdown syntax.  The Modgen Developer’s Guide section “Formatting of symbol notes” on page 217 describes the Modgen NOTE syntax.  In particular, Modgen NOTE syntax indicates a hard line break by a leading ‘>’ character, whereas markdown indicates a hard line break by a trailing double space on the preceding line.







