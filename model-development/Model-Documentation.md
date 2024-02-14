[Home](home) > [Model Development Topics](Model-Development-Topics) > **Model Documentation**

This topic describes how to author, incorporate and using model documentation
This topic describes how to incorporate documentation into model code,
how model developers can use it in an IDE or as doxygen-generated HTML content,
and how model users can access it.

**This topic is under construction and/or revision.**

#### Related topics
* [Authored Model Documentation](authored-model-documentation): How to organize, write, and incorporate authored material into a model's documentation
* [Generated Model Documentation](Generated-Model-Documentation): How to configure and use the symbol reference component of model documentation
* [Symbol Labels and Notes](Symbol-Labels-and-Notes): How to provide human-language labels and notes for model symbols
* [Model Code](model-code): How model code is organized into modules, syntactic islands, and C++
* [Model Code - Hiding syntactic islands](model-code#hiding-syntactic-islands)

#### Topic contents
* [Introduction and outline](#introduction-and-outline) 
* [Symbol documentation in model code](#symbol-documentation-in-model-code) How to provide human-language descriptive information in model code
* [Model user documentation](#model-user-documentation) How model users can access model documentation
* [Identifying missing symbol documentation](#identifying-missing-symbol-documentation) Describes options to identify missing symbol documentation
* [Model documentation produced by doxygen](#model-documentation-produced-by-doxygen) 

### Introduction and outline

Model documentation has two different audiences: model developers and model users.

Model developers use model documentation to navigate and understand model code.
They can access model documentation through an IDE like Visual Studio, through stand-alone developer documentation, or directly from the model source code.

Model users use model documentation to understand how the model works, and more specifically the meaning and proper use of a model's input parameters, output tables, and associated enumerations.
They access model documentation through the model UI or through stand-alone user documentation.

Model documentation has several possible sources:
* Authored documents for developers
* Authored documents for users
* Symbol labels and notes in structured comments in model code
* Symbol declarations and use in model code

This topic focuses on the latter two of these sources.
Examples use the `RiskPaths` model which is included in OpenM++ distributions.

[[back to topic contents]](#topic-contents)

### Symbol documentation in model code

This subtopic describes how to provide human-readable documentation for model symbols in model code.
Some of this documentation becomes available in the model's UI.

This subtopic contains the following sections:

* [The `languages` statement](#the-languages-statement) 
* [Symbol labels](#symbol-labels) 
* [Symbol notes](#symbol-notes) 

[[back to topic contents]](#topic-contents)

#### The `languages` statement

Each human language supported by a model has an associated _language code_ given
in the `languages` statement of the model.

A model is required to have a `languages` statement which declares at least one language.

For example,
```cpp
languages
{
   EN, //EN English						
   FR  //FR Français
};

//LABEL(EN,FR) English
//LABEL(FR,EN) Français
```
declares two languages `EN` and `FR`.
These codes can be used in model code
to provide language-specific documentation of model symbols.
OpenM++ imposes no limitations on language codes,
but it is strongly recommended to use the two-letter prefix of standard locale codes,
as in the example above.
Using upper case language codes helps them stand out in model code.
So, the suggested code for Spanish is `ES`,
and for German `DE`.
The OpenM++ UI renders model-independent text, e.g. the word `Run`,
using a human-language specific library.
Libraries for `EN` and `FR` are currently available.
If there is no library for a language specified in a model,
the UI will display model-specific content in that language,
but will fall back to one of the available libraries for model-independent text.

The first language listed in the `languages` statement is the _default language_ of the model,
which in this example is `EN`.
The default language of the model is usually the language in which the source code is written,
i.e. the choice of symbol names and the language of explanatory code comments.
The language presented initially in the UI might not be the default language,
but instead the language of the locale on the end user's device.
An end user can switch languages dynamically in the UI.

The trailing single-line comment (`//EN` and `//FR`) after each language code provides
a language-specific label for the language code declared previously in the line.
The UI uses these labels to display human-language versions of the model's available languages
when a user selects or changes the UI language.

The single line comments following the `languages` statement which start with `//LABEL` are optional.
They are used to explicitly provide a language-specific version of each language name in the other language.
For example,
`//LABEL(EN,FR)` provides the label to use in the UI
for the language code `EN` when the UI is displaying in French (`FR`).
The French translation of `English` is `Anglais`,
and the English translation of `Français` is `French`.
However, in the context of language switching in the UI,
it makes sense to instead show human-language labels
which are recognized by a native user of that language, rather than a translated version.
For example, an English native speaker with no knowledge of French
would recognize the word `English`
in the language selection screen, whether the current language of that screen is English or French.
They might not recognize the word `Anglais` had it been used instead.

For more details on specifying language specific labels, see [Symbol labels](#symbol-labels) below.

[[back to symbol documentation in model code]](#symbol-documentation-in-model-code)  
[[back to topic contents]](#topic-contents)  

#### Symbol labels

This section is organized into the following sub-sections:

* [Symbol labels: introduction](#symbol-labels-introduction)
* [Symbol labels: inline with declaration, e.g. `//EN`](#symbol-labels-inline-with-declaration-eg-en)
* [Symbol labels: `//LABEL`](#symbol-labels-label)
* [Symbol labels: `//LABEL` with two-part name](#symbol-labels-label-with-two-part-name)
* [Symbol labels: `//LABEL` with two-part name (explicit short name)](#symbol-labels-label-with-two-part-name-explicit-short-name)
* [Symbol labels: `//LABEL` with two-part name (Modgen scheme)](#symbol-labels-label-with-two-part-name-modgen-scheme)

##### Symbol labels: introduction

Labels for model symbols play an important role in the UI for a model,
providing comprehensible human-language text for  
* parameters,
* parameter dimensions,
* enumerations (classifications, ranges, partitions),
* enumerators of classifications,
* tables,
* table dimensions,
* table expressions,
* parameter groups (parameter hierarchy)
* table groups (table hierarchy),
* attributes.

Labels for model symbols are also used to aid a model developer using those symbols in the IDE.
The OpenM++ compiler uses a model's labels to construct doxygen comments in generated C++ code,
which are used by the IDE to display contextual pop-ups for symbols in the model C++ code,
as described 
[below](Model-Documentation#doxygen-brief-descriptions-for-model-symbols).

See the subtopic
[identifying missing symbol documentation](#identifying-missing-symbol-documentation)
in this topic for functionality to help identify missing labels or translations.
This can be helpful when publishing a model for external users.

[[back to symbol labels]](#symbol-labels)  
[[back to symbol documentation in model code]](#symbol-documentation-in-model-code).  
[[back to topic contents]](#topic-contents)  

##### Symbol labels: inline with declaration, e.g. `//EN`

Model symbols are declared in syntactic islands in model code.
A model symbol can have a _label_ for each human language
declared in the `languages` statement.
A symbol label can be provided where the symbol is declared using an in-line comment,
for example
```cpp
actor Person 
{
    //EN Union counter
    int unions = {0};	
...
```

To be recognized as a language label,
there must be no white space between `//` and the language code,
and some white space is required between the language code and the label text.
OpenM++ silently ignores unrecognized language codes.

In this example, a label is provided for the symbol `unions` by a comment
on the line immediately preceding the symbol declaration.
It can also be provided on the same line as the declaration by placing the trailing `//` comment there.

Model code sometimes declares a symbol positionally rather than using a name.
A label can be provided for a positionally-delcared symbol on the same line
or on the immediately preceding line,
just like for symbols with names.  
For example the table declaration
```cpp
table Person T01_LifeExpectancy //EN Life Expectancy
{
   {
      unit,           //EN Total simulated cases
      duration(),     //EN Total duration
      duration()/unit //EN Life expectancy decimals=3
   } //EN Quantities
};
``` 
provides a label for the table itself,
for each of the the three expressions in the table,
and for the expression dimension of the table,
all in the `EN` language of the model.

Notice that the positional location of the table expression dimension is
the trailing closing `}` of the expression dimension,
after all expressions.

[[back to symbol labels]](#symbol-labels)  
[[back to symbol documentation in model code]](#symbol-documentation-in-model-code).  
[[back to topic contents]](#topic-contents)  

##### Symbol labels: `//LABEL`

A symbol label can also be provided by a `//LABEL` comment in model code.
This is particularly useful for models which support more than one language.  

In the following example,
the `EN` label for the `SimulationCases` parameter is provided where it is declared
```cpp
parameters {
    //EN Number of cases in run (over all members)
    long long SimulationCases;
};
```
and the French language version of the label is provided elsewhere using `//LABEL`
```cpp
//LABEL(SimulationCases,FR) Nombre de cas (dans tous les membres de l'execution)
```

To be recognized as a human-language label,
there must be no white space between `//` and `LABEL`.
Subsequent white space is optional.
The arguments to `//LABEL` are the symbol name and the language code,
which to be recognized must be one of those declared in the 
[`languages` statement](#the-languages-statement).

OpenM++ silently ignores unrecognized symbol names and language codes in `//LABEL` comments.  
*Modgen-specific*: Modgen treats a `LABEL` comment with an unrecognized symbol or language as an error.
Note that OpenM++ has other mechanisms to help model devs identify missing or mistyped labels described
[here](#identifying-missing-symbol-documentation).

[[back to symbol labels]](#symbol-labels)  
[[back to symbol documentation in model code]](#symbol-documentation-in-model-code).  
[[back to topic contents]](#topic-contents)  

##### Symbol labels: `//LABEL` with two-part name

The `//LABEL` syntax uses a two-part name to provide a label for the dimension of a parameter or table,
for an expression of a table,
for the expression dimension of a table,
and for classification levels (enumerators).

The first part of a two-part name is the name of the parameter, table, or classification.  
The second part of a two-part name denotes the dimension, expression, or enumerator.

The separator for a two-part name in a `LABEL` comment can be either `::` or `.`.  
*Modgen-specific*: Modgen recognizes only `.` as a separator in two-part names.  

There are two ways to specify the second part of a two-part name:  
* the explicit short name, or
* the Modgen naming scheme.

[[back to symbol labels]](#symbol-labels)  
[[back to symbol documentation in model code]](#symbol-documentation-in-model-code).  
[[back to topic contents]](#topic-contents)  

##### Symbol labels: `//LABEL` with two-part name (explicit short name)

In the following example,
the dimensions and expressions of the table `TotalPopulationByYear` have been given
[explicit short names](external-names#explicit-name):
```cpp
table Person TotalPopulationByYear //EN Life table
{
   //EN Curtate age
   age => integer_age +
   *
   {
      pop => unit,   //EN Population start of year
      py => duration() //EN Average population in year
   } //EN Quantity
};
```

The following `//LABEL` statements provide a French language label
for the table dimensions and expressions using their explicit short names `age`, `pop`, and `py`:
```cpp
//LABEL(TotalPopulationByYear.age,FR) Âge intègre
//LABEL(TotalPopulationByYear.pop,FR) Population au début de l'année
//LABEL(TotalPopulationByYear.py,FR) Population moyenne pendant l'année
```
The expression dimension of a table is a special case.
It uses the fixed name `expression_dimension` as the second part of the two-part name.

Continuing the above example,
a French version of the expression dimension of the table is supplied by
```cpp
//LABEL(T01_LifeExpectancy.expression_dimension,FR) Quantité
```
This string is displayed in the UI in the header of the table's expressions.

Here's another example showing `//LABEL` comments with
[explicit short names](external-names#explicit-name)
to provide French versions for the dimensions
of the parameter `UnionDurationBaseline` in `RiskPaths`:
```cpp
   double UnionDurationBaseline
      union_order => [UNION_ORDER]      //EN Union order
      union_dur   => [UNION_DURATION];  //EN Union duration
   //LABEL(UnionDurationBaseline.union_order,FR) Ordre d'union
   //LABEL(UnionDurationBaseline.union_dur,FR) Durée d'union
```

Here's an example showing `//LABEL` comments with
[explicit short names](external-names#explicit-name)
to provide the translation for the levels (enumerators)
of the classification `UnionDurationBaseline` in `RiskPaths`:
```cpp
classification UNION_ORDER 		//EN Union order
{
   first => UO_FIRST,  //EN First union 				
   second => UO_SECOND //EN Second union 				
};
//LABEL(UNION_ORDER.first,FR) Première
//LABEL(UNION_ORDER.second,FR) Deuxième
```

[[back to symbol labels]](#symbol-labels)  
[[back to symbol documentation in model code]](#symbol-documentation-in-model-code).  
[[back to topic contents]](#topic-contents)  

##### Symbol labels: `//LABEL` with two-part name (Modgen scheme)

The other method to specify the second part of a two-part name in a `//LABEL` comment uses the naming scheme used in Modgen for `//LABEL`.

In the Modgen naming scheme,
a `LABEL` comment for a parameter dimension has the form  
`//LABEL(ParameterName.DimN,LANG) text`  
where `N` is `{0,1,...,rank-1}`,
`rank` is the number of parameter dimensions,
`LANG` is the language code,
and `text` is the label.

and a `LABEL` comment for a table dimension has the form  
`//LABEL(TableName.DimN,LANG) text`  
where `N` is `{0,1,...,rank}`,
`rank` is the number of classificatory dimensions in the table,
`LANG` is the language code,
and `text` is the label.  
**NB:** The naming scheme for table dimensions differs from that used for default
[short names](external-names).
Unlike a default short name, it *includes* the expression dimension of the table in the numbering.

In the Modgen naming scheme,
a `LABEL` comment for a table expression has the form  
`//LABEL(TableName.ExprN,LANG) text`  
where `N` is `{0,1,...,expressions}`,
`expressions` is the number of expressions in the table,
`LANG` is the language code,
and `text` is the label.

Here's the version of the French translation for the labels of the previous example
using the Modgen naming scheme:
```cpp
//LABEL(TotalPopulationByYear.Dim0,FR) Âge intègre
//LABEL(TotalPopulationByYear.Expr0,FR) Nombre total de cas simulés
//LABEL(TotalPopulationByYear.Expr1,FR) Durée totale
//LABEL(TotalPopulationByYear.Expr2,FR) Espérance de vie
```

[[back to symbol labels]](#symbol-labels)  
[[back to symbol documentation in model code]](#symbol-documentation-in-model-code).  
[[back to topic contents]](#topic-contents)  

#### Symbol notes

A model symbol can have an associated descriptive _note_.
The note for a published symbol can be viewed in the UI in context by clicking the information icon.

The text for a note is given in model code using a `NOTE` comment.  
For example
```cpp
/*NOTE(Person.FirstPregEvent, EN)
    The first pregnancy event. This is the main event of analysis and
    censors all future union events.
*/
```
provides a note in the human language `EN` for the event `FirstPregEvent` in the `Person` entity.

The rules for two-part symbol names in `NOTE` comments are the same as those for `//LABEL` given above.

To be recognized as a human-language note,
there must be no white space between `/*` and `NOTE`.
Subsequent white space is optional.

A note provided for the special symbol `model` will be displayed
as introductory text in the model UI and in
[Generated Model Documentation](Generated-Model-Documentation).

The text of a note can contain formatting indicators which control how the text is rendered.
The OpenM++ UI recognizes markdown formatting in a note when it displays it in the UI.
For an overview of basic markdown syntax with examples, please see 
[Markdown Basic Syntax](https://www.markdownguide.org/basic-syntax/)

The text of a note can contain the special embedded construct `GetLabel(SymbolName)`
where `SymbolName` is the name of a model symbol.
The OpenM++ compiler will expand the embedded construct to the label of the named symbol
in each human language version of the note.
For example, in the human language `EN`,
`GetLabel(SimulationCases)` in the body of a Note will expand to
`Number of cases in run (over all members)`.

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

When a note is displayed in the UI as context-sensitive help using the information button,
the text of a topic link is displayed and highlighted as a link,
but clicking on the link has no effect.

Modgen formatting indicators in notes are described in the Modgen Developer’s Guide
in section “Formatting of symbol notes” on page 217.
By default, the OpenM++ compiler identifies and converts Modgen formatting indicators
to equivalent markdown when it encounters a note in model code.

If a model uses markdown exclusively in notes, this conversion can be disabled using the following statement:
```cpp
options convert_modgen_note_syntax = off;
```
In practice, markdown and Modgen formatting indicators
can often co-exist in a `NOTE` comment without interfering.

[[back to symbol documentation in model code]](#symbol-documentation-in-model-code)  
[[back to topic contents]](#topic-contents)  

### Model user documentation

When a model is built,
model labels and notes for selected symbols are published to the database,
for all human languages declared in the model.
Labels and notes for model symbols which are not available to the end user when the model is run are not published.
This includes parameters and tables suppressed from the model at build time
and associated classifications, ranges, and partitions not used by other published symbols.
Information on attributes is published only if the model was built with microdata output enabled.

Labels are used extensively in the OpenM++ UI, for example to label parameter and table names,
dimensions,
and the names of classification levels.
Notes for parameters and tables are immediately available in the UI in context by clicking the information icon.
These notes are rendered in the UI using markdown indicators in the note text.

Label and note information for published symbols are in the model database and can be accessed outside of the model.
This information can be extracted using the `dbcopy` utility,
the `oms` application,
or (perhaps) using user-written utility functions in a language like `R` (using `oms`).

[[back to symbol documentation in model code]](#symbol-documentation-in-model-code)  
[[back to topic contents]](#topic-contents)

### Identifying missing symbol documentation

A common issue for model developers is to identify undocumented symbols,
and, once identified, insert the missing documentation in the model source code.

The OpenM++ compiler supports a family of options to aid that process.
Each member of the family targets a specific kind of missing documentation.
When an option is set to `on`,
the compiler will generate a warning for each occurrence of missing documentation of that kind.
The warning includes the model code file and line where the symbol was declared,
except for missing translation warnings which instead give the location of the untranslated text.
In an IDE like Visual Studio, double-clicking on the warning in the log window
navigates immediately to that model source code location in the IDE editor.

By default these options are `off`.
Multiple options can be turned `on` at the same time.

Here's an example to identify all published parameters in `RiskPaths`
which have no descriptive note in the model's default language.
Inserting the following line in `ompp_framework.ompp`
```cpp
options missing_note_warning_published_parameter = on;
```
causes the compiler to emit warnings like:
```
1>../code/Unions.mpp(39): warning : missing note for published parameter 'AgeBaselineForm1'
1>../code/Fertility.mpp(21): warning : missing note for published parameter 'AgeBaselinePreg1'
1>../code/Mortality.mpp(25): warning : missing note for published parameter 'CanDie'
1>../code/Mortality.mpp(26): warning : missing note for published parameter 'ProbMort'
1>../code/Unions.mpp(45): warning : missing note for published parameter 'SeparationDurationBaseline'
1>../code/Unions.mpp(42): warning : missing note for published parameter 'UnionDurationBaseline'
1>../code/Fertility.mpp(24): warning : missing note for published parameter 'UnionStatusPreg1'
```

Here's an example which identifies all published symbols in `IDMM`
which have a descriptive label or note in the default language,
but whose translation is missing in one of the model's other languages.
The source of `IDMM` was changed for this example to deliberately create missing translations.

Inserting the following lines in `ompp_framework.ompp`
```cpp
options missing_translated_label_warning_published_any = on;
options missing_translated_note_warning_published_any = on;
```
causes the compiler to emit warnings like: 
```
1>../code/HostCore.mpp(89): warning : missing 'FR' translated label for published symbol 'event_count'
1>../code/HostCore.mpp(82): warning : missing 'FR' translated note for published symbol 'NumberOfHosts'
```

For missing translation warnings,
the warning code location is the location of the label or note in the default language,
not the location of the symbol declaration.
That's so the warning can be used to navigate to the text to be translated.

The missing translated note warning above gave the code location `HostCore.mpp(82)`.  
Here's an extract of the code starting at that location (line 82):
```cpp
/*NOTE(NumberOfHosts,EN)
This number does not change during the simulation
because there are no births, immigration, or deaths.
*/
```
Double-clicking the warning in an IDE navigates directly to that `NOTE` in the IDE editor.
The associated parameter `NumberOfHosts` is declared elsewhere.

The following table lists the available options to emit warnings for missing symbol documentation,
grouped by category.
The Scope column shows what produces a warning for the given option.
For example, the `missing_label_parameter` option produces a warning for
a missing label for a parameter or for a parameter group.
It does not produce a missing label warning for a parameter dimension.
That's because the default label for a parameter dimension
is copied from the label of the enumeration for the dimension,
and is usually sufficient.
The scope of each option is deliberately restricted to produce useful actionable warnings.

Option                            | Scope
----------------------------------|------
**Labels** | 
&nbsp;&nbsp;missing_label_warning_enumeration | classification, classification level, range, partition
&nbsp;&nbsp;missing_label_warning_parameter | parameter, parameter group
&nbsp;&nbsp;missing_label_warning_table | table, table expression, table group
&nbsp;&nbsp;missing_label_warning_attribute | attribute
**Labels - Published** | 
&nbsp;&nbsp;missing_label_warning_published_enumeration | as above, but only if published
&nbsp;&nbsp;missing_label_warning_published_parameter |  as above, but only if published
&nbsp;&nbsp;missing_label_warning_published_table |  as above, but only if published
&nbsp;&nbsp;missing_label_warning_published_attribute |  as above, but only if published
**Notes - Published** | 
&nbsp;&nbsp;missing_note_warning_published_parameter | published parameter
&nbsp;&nbsp;missing_note_warning_published_table | published table
&nbsp;&nbsp;missing_note_warning_published_attribute | published attribute
**Translated Labels and Notes** | 
&nbsp;&nbsp;missing_translated_label_warning_any | any symbol with an explicit label provided in the model's default language
&nbsp;&nbsp;missing_translated_note_warning_any | any symbol with a note provided in the model's default language
**Translated Labels and Notes - Published** | 
&nbsp;&nbsp;missing_translated_label_warning_published_any | as above, but only for published symbols
&nbsp;&nbsp;missing_translated_note_warning_published_any | as above, but only for published symbols

[[back to topic contents]](#topic-contents)


### Doxygen brief descriptions for model symbols

This subtopic describes doxygen brief descriptions created by the OpenM++ compiler for model symbols.
An IDE such as Visual Studio can use these doxygen labels to provide information on model symbols used in C++ model code directly from the code editor.
Syntactic islands in model code should be hidden so that doxygen and the IDE can correctly parse the C++ portions of the model project, as described in [Model Code - Hiding syntactic islands](model-code#hiding-syntactic-islands).

This subtopic contains the following sections:

* [Background on doxygen](#background-on-doxygen) 
* [RiskPaths example](#riskpaths-example) 
* [Examples of doxygen brief descriptions](#examples-of-doxygen-brief-descriptions) 

[[back to topic contents]](#topic-contents)  

#### Background on doxygen

Doxygen is a widely used tool which generates human-readable hyperlinked HTML documentation for a C++ project.
Doxygen fully parses the project's C++ source code for symbols and symbol references, and will incorporate descriptive information provided in specially-structured comments in the C++ source code.
Here's an example of a structured doxygen comment in the C++ source code of the OpenM++ compiler:

```cpp
class CodeBlock : public list<string>
{
public:
...
    /**
     * Push block of code at the top of the list.
     * No indentation applied (assuming zero indent at the top)
     *
     * @param   push_block The block of code to be inserted.
     */
    void push_header(const CodeBlock & push_block);
...
};
```

In this example the comment block starting with `/**` tells doxygen to parse the comment block for structured descriptive text about the C++ symbol whose declaration or definition follows in the code.
Doxygen takes the first line of the comment block as a brief description of the symbol `push_header`.

Doxygen recognizes several ways to supply information in structured comments.
For example, the following supplies only the doxygen 'brief description' for `push_header`:

```cpp
class CodeBlock : public list<string>
{
public:
...
    /// Push block of code at the top of the list.
    void push_header(const CodeBlock & push_block);
...
};
```

Doxygen is so widely used that some IDEs (e.g. Visual Studio) scan a project's C++ source code for doxygen comments to improve functionality.
For example, in the Visual Studio C++ project for the OpenM++ compiler, hovering the cursor over the symbol `push_header` in line 347 of the module `CodeGen.cpp` causes the IDE to display a pop-up which includes information extracted from the doxygen comment for `push_header` which the IDE found elsewhere in the project:

![IDE Doxygen example](./images/model_development/model_documentation_doxygen_2022-11-29.png "IDE Doxygen example")

[[back to doxygen brief descriptions for model symbols]](#doxygen-brief-descriptions-for-model-symbols)  
[[back to topic contents]](#topic-contents)  

#### RiskPaths example

The OpenM++ compiler generates C++ code which declare C++ symbols to implement model symbols declared in syntactic islands in model code.

For example, the model code which declares the `unions` attribute of the `Person` entity in the `Unions.mpp` module in `RiskPaths` is

```cpp
actor Person 
{
	//EN Union counter
	int unions = {0};	
...
```

The OpenM++ compiler parses this code and creates the following C++ code in `om_declarations.h` to implement the `unions` attribute:

```cpp
class Person : public Entity<Person>
{
public:
...
    /// attribute(simple) int: Union counter
    unions_om_type unions;
...
```

The OpenM++ compiler generated a line of C++ code to declare `unions` as well as a preceding doxygen comment containing the doxygen brief description.  The doxygen brief description = generated by the OpenM++ compiler has two parts.  The first part gives the kind of symbol (a simple attribute) and the the underlying type (`int`).  The second part after the `:` is the symbol label provided in model code, in the default language of the model (`EN` for `RiskPaths`).

If the RiskPaths project is opened in Visual Studio and the model built, hovering the cursor over the symbol `unions` in line 148 of the module `Unions.mpp` causes the IDE to display a pop-up for that symbol:

![IDE RiskPaths example](./images/model_development/model_documentation_riskpaths_ide_2022-11-29.png "IDE RiskPaths example")

The first line of the popup displays C++ information for `unions`, which can contain useful information like  array shape, C++ type, and the containing class.  In this example, the first line gives the kind of entity of the `unions` attribute, namely `Person`.
The second line of the popup displays the doxygen brief description for `unions` generated by the OpenM++ compiler.  In this example, it shows that `unions` is a simple assignable attribute of type int, with label `Union counter`.

[[back to doxygen brief descriptions for model symbols]](#doxygen-brief-descriptions-for-model-symbols)  
[[back to topic contents]](#topic-contents)  

#### Examples of doxygen brief descriptions

The following table shows, for each kind of model symbol, an example from `RiskPaths` and the doxygen brief description generated by the OpenM++ compiler.  The brief description will appear in a pop-up if the cursor is hovered over the symbol in the Visual Studio IDE, as illustrated above.

Kind of symbol|RiskPaths symbol|Generated brief description|Remarks
--------------|------|-----------------|-------
attribute|`age`   |`attribute(built-in) Time: age` | The type of the built-in attribute `age` is `Time`
attribute|`parity_status` | `attribute(simple) PARITY_STATE: Parity status derived from the state parity` | `parity_status` is a simple assignable attribute of type `PARITY_STATE` (a classification)
attribute|`integer_age` | `attribute(identity) LIFE: Current integer age` | `integer_age` is an identity attribute whose RHS is the expression `COERCE( LIFE, self_scheduling_int(age) )`
classification|`PARITY_STATE` | `Classification {0...1}: Parity status` | The range of possible values is shown.
classification level|`PS_PREGNANT` | `Classification PARITY_STATE(PS_PREGNANT): Pregnant` | The Visual Studio IDE also gives the integer value of the classification level.
range|`LIFE` | `Range {0...100}: Simulated age range` | The range of possible values is shown.
partition|`AGEINT_STATE` | `Partition {0...11}: 2.5 year age intervals` | The range of possible values is shown.
entity function|`Union1DissolutionEvent`|`Implement the event Union1DissolutionEvent when it occurs in the Person entity (model code)`| The label of the function from model code is shown, followed by `(model code)` to indicate the provenance of the function definition.
parameter|`ProbMort`|`Parameter double: Death probabilities`| The Visual Studio IDE also gives the shape of array parameters which for `ProbMort` is 101.

[[back to doxygen brief descriptions for model symbols]](#doxygen-brief-descriptions-for-model-symbols)  
[[back to topic contents]](#topic-contents)  

### Model documentation produced by doxygen

The section [Background on doxygen](#background-on-doxygen) mentioned that the doxygen application can generate hyperlinked HTML documentation for a C++ project.  After the OpenM++ compiler has run and produced the C++ code to implement a model, a complete C++ project for that model exists.  Doxygen can be run with this project as input to create hyperlinked HTML documentation of the C++ code of the model.  An example doxygen input file for `RiskPaths` is located at `OM_ROOT/models/RiskPaths.doxyfile`.  Below is a screenshot of a browser displaying the C++ documentation produced by doxygen for `RiskPaths`: 

![Doxygen documentation for RiskPaths](./images/model_development/model_documentation_riskpaths_doxygen_2022-11-30.png "Doxygen documentation for RiskPaths")

The screenshot shows information for the `Person` member function `timeUnion1DissolutionEvent()` which is an event time function supplied in model code.
Note that hovering over the symbol `union_duration` in the model source code gives summary information about the symbol, a bit like the display in the Visual Studio IDE.  Note also the References section below the function body, which lists all non-local variables used in the function with each hyperlinked to its section elsewhere in the doxygen-generated HTML documentation.

The documentation generated by doxygen for RiskPaths is based not just on model code.
It is also based on C++ code generated by the OpenM++ compiler and fixed framework OpenM++ code.  That code is rarely pertinent to a model developer.  Future enhancements may remove those superfluous portions from doxygen output and add customized doxygen sections targetted to model developers.

[[back to topic contents]](#topic-contents)  
