[Home](home) > [Model Development Topics](Model-Development-Topics) > **Model Documentation**

This topic describes how to author, build and access model documentation.

**This topic is under construction and/or revision.**

#### Related topics
* [Authored Model Documentation](authored-model-documentation): The autonomous authored component of model documentation 
* [Generated Model Documentation](Generated-Model-Documentation): The symbol reference component of model documentation
* [Model Languages](Model-Languages): The human languages supported by a model
* [Model Symbols](Model-Symbols): Symbols in model code and in the user interface
* [Symbol Labels and Notes](Symbol-Labels-and-Notes): Human-language labels and notes for model symbols

#### Topic contents
* [Introduction and outline](#introduction-and-outline) 
* [Target audiences](#target-audiences) Users, model developers, content developers
* [Building documentation](#building-documentation) 
* [Accessing documentation](#accessing-documentation) Through the user interface, OpenM++ utilities, or a stand-alone file
* [Documentation components](#documentation-components) Authored and generated
* [Documentation editions](#documentation-editions) User edition and developer edition
* [Sources of documentation](#sources-of-documentation) Where documentation comes from
* [Exploring internals using doxygen](#exploring-internals-using-doxygen) Going down the rabbit hole of OpenM++ internals

### Introduction and outline

Examples use the `RiskPaths` model which is included in OpenM++ distributions.

[[back to topic contents]](#topic-contents)

### Target audiences

Model documentation has several different audiences: 
* [model users](#model-users)
* [model developers](#model-developers) 
* [content developers](#content-developers)

#### Model users

Model users need to understand the model in general, including its
* substance
* methods
* intended uses
* limitations 

Users who run the model also need to understand the meaning and proper use of the 
[model symbols](Model-Symbols) 
exposed through the user interface, run downloads, or through external tools like R or Python.
Those symbols consist of exposed  
* input parameters
* output tables
* entity attributes in microdata
* enumerations associated with exposed parameters, tables, and attributes.

Typically, only a subset of model symbols are exposed to model users.
Model users typically access model documentation through the model UI, 
or perhaps using a stand-alone PDF or HTML 'User Edition' file built and provided by a model developer.

[[back to target audiences]](#target-audiences)  
[[back to topic contents]](#topic-contents)

#### Model developers

Model developers need to understand all aspects of the model:
* probe the model to understand or debug issues
* understand internal relationships and dependencies among symbols and code
* develop new functionality coherent with existing code
They access model documentation through the model UI, 
or perhaps by directly opening a previously built HTML 'Developer Edition' file. 
The also access model documentation capabilities of an IDE like Visual Studio when working with the model source code.
Typically, model developers access all of the models symbols,
including symbols not directly relevant to model users such as entity sets, functions, and model code modules,
as well as parameters, tables, entity attributes, and enumerations not visible to users.

[[back to target audiences]](#target-audiences)  
[[back to topic contents]](#topic-contents)

#### Content developers

Content developers use model documentation to review and author model documentation,
focusing on
* introducing the model to new users
* presenting the subject matter of the model
* reviewing the coherence and coverage of model documentation

[[back to target audiences]](#target-audiences)  
[[back to topic contents]](#topic-contents)

### Building documentation

By default, model documentation is built as an intrinsic step in the model build process.
Building model documentation for a large model can take noticeable time,
so a model developer might want to turn it off to speed development cycles,
and turn it back on from time to time to refresh the 'Developer Edition' model documentation for their own use,
or to build a final 'User Edition' of model documentation for deployment.

In Visual Studio, the Model project OpenM++ property page contains an option to turn it on or off:

![Model property page in Visual Studio](./images/model_development/generated_model_documentation_model_property_page_2023-12-13.png "Model property page in Visual Studio")

In development environments using `make`, setting the `MODEL_DOC_DISABLE` variable will disable the model documentation build step.

The most recently built version of model documentation will continue to be available from the model UI,
even after the model is rebuilt.

[Symbol Labels and Notes](Symbol-Labels-and-Notes) 
for symbols exposed to the user are always published and used by the model UI to display context-specific information on exposed parameters, tables, and enumerations.

Which 
[documentation components](#documentation-components) 
are built can be controlled using the following options in model code, e.g. in the model code module `code/ompp_options.ompp`:

```code
options authored_documentation = on;
options generated_documentation = on;
```

If a model has no autonomous authored component,
model documentation consists of the only the generated component, the "Symbol Reference"

[[back to topic contents]](#topic-contents)

### Accessing documentation

For each model language, the two 
[components of model documentation](#documentation-components) 
are built and assembled into files to which the model UI links.

Model documentation is available in the UI by clicking the 'book' icon in several places:  
* the landing page listing the models
* the title bar at the top of every page
* the information page for a symbol

On t



 an HTML file in a sub-directory of the `bin` directory.
For `RiskPaths`, the files are

`RiskPaths/.../bin/doc/RiskPaths.doc.EN.html`  
and
`RiskPaths/.../bin/doc/RiskPaths.doc.FR.html`  



For generality, a `json` configuration file is also written to tell the OpenM++ UI which file is to be sued for which model language.
The file is 

and for RiskPaths is this

```json
{
"ModelDoc": [
   {
   "LangCode": "EN",
   "Link": "RiskPaths.doc.EN.html"
   },
   {
   "LangCode": "FR",
   "Link": "RiskPaths.doc.FR.html"
   }
]
}
```


Content to follow.

Labels are used extensively in the OpenM++ UI, for example to label parameter and table names,
dimensions,
and the names of classification levels.
Notes for parameters and tables are immediately available in the UI in context by clicking the information icon.
These notes are rendered in the UI using markdown indicators in the note text.

Label and note information for published symbols are in the model database and can be accessed outside of the model.
This information can be extracted using the `dbcopy` utility,
the `oms` application,
or (perhaps) using user-written utility functions in a language like `R` (using `oms`).


The generated stand-alone documentation,
in each of the model's supported languages,
is written to files in the folder...



[[back to topic contents]](#topic-contents)

### Documentation components

Model documentation consists of two components which can work synergistically: 
1.	A configurable Symbol Reference of generated cross-referenced content on parameters, tables, enumerations, etc.,
2.	optional autonomous cross-linked authored model documentation which can include downloadable auxiliary material.

[[back to topic contents]](#topic-contents)

### Documentation editions

There are two versions of Model Documentation: user-oriented or developer-oriented, selected at build time using an option.

When a model is built,
model labels and notes for selected symbols are published to the database,
for all human languages declared in the model.
Labels and notes for model symbols which are not available to the end user when the model is run are not published.
This includes parameters and tables suppressed from the model at build time
and associated classifications, ranges, and partitions not used by other published symbols.
Information on attributes is published only if the model was built with microdata output enabled.

[[back to topic contents]](#topic-contents)

### Sources of documentation

Content to follow.

Model documentation has several possible sources:  
* Authored documents for developers
* Authored documents for users
* Symbol labels and notes in structured comments in model code
* Symbol declarations and use in model code

[[back to topic contents]](#topic-contents)

### Exploring internals using doxygen

The wiki subtopic [Background on doxygen](Model-Symbols#background-on-doxygen) mentions that the doxygen application can generate hyperlinked HTML documentation for a C++ project.  After the OpenM++ compiler has run and produced the C++ code to implement a model, a complete C++ project for that model exists.  Doxygen can be run with this project as input to create hyperlinked HTML documentation of the C++ code of the model.  An example doxygen input file for `RiskPaths` is located at `OM_ROOT/models/RiskPaths.doxyfile`.  Below is a screenshot of a browser displaying the C++ documentation produced by doxygen for `RiskPaths`: 

![Doxygen documentation for RiskPaths](./images/model_development/model_documentation_riskpaths_doxygen_2022-11-30.png "Doxygen documentation for RiskPaths")

The screenshot shows information for the `Person` member function `timeUnion1DissolutionEvent()` which is an event time function supplied in model code.
Note that hovering over the symbol `union_duration` in the model source code gives summary information about the symbol, a bit like the display in the Visual Studio IDE.  Note also the References section below the function body, which lists all non-local variables used in the function with each hyperlinked to its section elsewhere in the doxygen-generated HTML documentation.

The documentation generated by doxygen for RiskPaths is based not just on model code.
It is also based on C++ code generated by the OpenM++ compiler and fixed framework OpenM++ code.  That code is rarely pertinent to a model developer.  Future enhancements may remove those superfluous portions from doxygen output and add customized doxygen sections targetted to model developers.

[[back to topic contents]](#topic-contents)  
