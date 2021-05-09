## This page is under construction

This page contains general information about the source code of OpenM++ models, with links to more specific topics.

References to Modgen in this documentation refer to the Statistics Canada Modgen platform. Models with a single set of source code from which either a Modgen executable or an OpenM++ executable can be built are called cross-compatible models (x-compatible for short).

### OpenM++ language and C++

OpenM++ models are written in two languages: the OpenM++ language and the C++ language.  The OpenM++ language portions of a model's source code specify the *declarative* aspects of a model, for example the model's classifications, parameters, entities, attributes, events, and tables.  The C++ language portions of a model's source code specify the *procedural* aspects of a model, for example statements which change an entity's attributes when an event occurs in the simulation.

### Model code folder and model source files

The source code of an OpenM++ model is in one or more source files located in a  single model code folder, eg `Alpha2/code` for the Alpha2 model.  Each source file has an extension which determines its language and role when the model is built.

- `*.h` C++ header files included by other source files.
- `*.cpp` C++ source files, can also contain OpenM++ source
- `*.mpp` OpenM++ source files, can also contain C++ source
- `*.ompp` OpenM++ source, can also contain C++ code (ignored by Modgen)
- `modgen_*.ompp` Modgen source, can also contain C++ source (ignored by OpenM++)

The names and extensions `*.ompp` and `modgen_*.mpp` allow selected model source files to be processed exclusively by OpenM++ or exclusively by Modgen.  This can be useful for x-compatible models.

The following model source files must be present, but may be empty:

- `custom.h` C++ header file containing model-specific declarations.
- `custom_early.h` C++ header file containing model-specific declarations early in header file inclusion order.

The following model source file is present, by convention:

- `ompp_framework.ompp` Model-specific source file containing `use` statements which specify the names of additional source modules to be included when the model is built. Those additional source modules are supplied with OpenM++ and are located in the `OM_ROOT/use` folder.

Some source files in the OpenM++ model code folder have fixed names and fixed content.  Typically the model developer copies them to the model `code` folder from an example model in the OpenM++ distribution, eg `NewCaseBased` or `NewTimeBased`.

- `case_based.h` Standard declarations for a case-based model.
- `time_based.h` Standard declarations for a time-based model.
- `modgen_case_based.mpp` Modgen-specific implementaiton of the simulation core of a case-based model.
- `modgen_time_based.mpp` Modgen-specific implementaiton of the simulation core of a time-based model.

### The model Default scenario

As part of the build process, a model requires a starting scenario with a complete set of values for all input parameters.  By convention, that scenario is named `Default` and files containing the values of all input parameters are in the folder `*model*/Parameters/Default`. 

### The model build process

The model build process uses the model source to construct an executable and accompanying database which implements the model.  The build process has two main parts.

#### Part 1: OpenM++ compilation

  In the first, the OpenM++ compiler reads the files in the model source folder, checks for possible errors, and generates additional C++ files in 
When a model is built, the OpenM++ compiler reads the OpenM++ language portions of  the model source code and generates a C++ files to implement it.  The OpenM++ compiler also extracts C++ code from `*.mpp` and `*.ompp` files and assembles it into a C++ generated file.

#### Part 2: C++ compilation

### Model source code

content to follow

content to follow

### The OpenM++ language


### The OpenM++ API


### Model source code and the IDE

content to follow
