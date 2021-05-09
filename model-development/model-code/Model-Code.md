## This page is under construction

This page contains general information about the source code of an OpenM++ model.  It describes model source code in broad terms, the contents of a model source code folder including source code file names and file extensions, and the Default scenario.  It also outlines the build process which transforms model source code into an executable and accompanying database.

For more specific information about model code, please see

* [The OpenM++ language](Forthcoming-Content)
* [The OpenM++ API](Forthcoming-Content)
* [Inside OpenM++ code modules: syntactic islands and C++](Forthcoming-Content)
* [C++ language issues in C++ model code](Forthcoming-Content)
* [IDE issues in model code](Forthcoming-Content)

Topics on this page:
* [OpenM++ language and C++](#OpenM++-language-and-C++)
* [Model code folder and model source files](#Model-code-folder-and-model-source-files)
* [The model Default scenario](#The-model-Default-scenario)
* [The model build process](#The-model-build-process)

References to Modgen in this documentation refer to the Statistics Canada Modgen platform. Models with common source code from which either a Modgen executable or an OpenM++ executable can be built are called cross-compatible models (x-compatible for short).  While Modgen may be mentioned in this documentation, it is not required to develop an OpenM++ model.

### OpenM++ language and C++

OpenM++ models are written in two languages: the OpenM++ language and the C++ language.  The OpenM++ language is used to specify the *declarative* aspects of a model, for example the model's classifications, parameters, entities, attributes, events, and tables.  The C++ language is used to specify the *procedural* aspects of a model, for example the statements which change an entity's attributes when an event occurs in the simulation.

### Model code folder and model source files

The source code of an OpenM++ model is in one or more source files located in a  single model code folder, eg `Alpha2/code` for the Alpha2 model.  Each source file has an extension which determines its language and role when the model is built.

* `*.h` C++ header files included by other source files.
* `*.cpp` C++ source files, can also contain OpenM++ source
* `*.mpp` OpenM++ source files, can also contain C++ source
* `*.ompp` OpenM++ source, can also contain C++ code (ignored by Modgen)
* `modgen_*.ompp` Modgen source, can also contain C++ source (ignored by OpenM++)

The names and extensions `*.ompp` and `modgen_*.mpp` allow selected model source files to be processed exclusively by OpenM++ or exclusively by Modgen.  This is useful for x-compatible models.

The following model source files must be present, but may be empty:

* `custom.h` C++ header file containing model-specific declarations.
* `custom_early.h` C++ header file containing model-specific declarations early in header file inclusion order.

The following model source file is present, by convention:

* `ompp_framework.ompp` Model-specific source file containing `use` statements which specify the names of additional source modules to be incorporated when the model is built. Those additional source modules are supplied with OpenM++ and are located in the `OM_ROOT/use` folder.

Some source files in the OpenM++ model code folder have fixed names and fixed content.  Typically the model developer copies them to the model `code` folder from an example model in the OpenM++ distribution, eg from `OM_ROOT/models/NewCaseBased/code` or `OM_ROOT/models/NewTimeBased/code`.  They are:

* `case_based.h` Model-independent declaration of a strucutre used in case-based models.
* `modgen_case_based.mpp` Model-independent implementation of the simulation core of a case-based model (for Modgen).
* `modgen_time_based.mpp` Model-independent implementation of the simulation core of a time-based model (for Modgen).

### The model Default scenario

As part of the build process, a model requires a starting scenario with a complete set of values for all input parameters.  By convention, that scenario is named `Default` and files containing the values of all input parameters are in the subfolder `Parameters/Default` of the model folder. It is possible to publish multiple scenarios when a model is built.  For more information, see [Model Run: How model finds input parameters](Model-Run-and-Parameters).

### The model build process

The model build process uses the model source and the Default scenario to construct an executable and accompanying database which implement the model.  The model build process can be launched by issuing a command inside an Integrated Development Environment (IDE) such as Visual Studio on Windows, or Visual Studio Code on Linux or MacOS.  The build process can also be launched by a command line utility such as msbuild on Windows or make in Linux.  For more information please see [Model development in OpenM++](Home#Model-development-in-OpenM++).

#### Part 1: OpenM++ build

The OpenM++ compiler reads and parses the files in the model source folder and the files for the Default scenario, checks for errors, and performs the following steps:
- Extracts the C++ portions of model source from `*.mpp` and `*.ompp` files and assembles them into a single C++ source file.
- Generates a C++ header file and a C++ source file which implement the model as specified in the OpenM++ language portions of the model source.
- Generates a C++ file which contains the values of invariant parameters.
- Creates a new empty database for the model if needed.
- Publishes the model's metadata to the database: classifications, parameter definitions, table definitions, parameter and table hierarchies, labels and notes, etc.
- Publishes the Default scenario to the database, ie the values of all modifiable parameters in the Default scenario.  Publishes additinal scenrios if requested.

#### Part 2: C++ build

After Part 1 completes, a C++ compiler is invoked.  The input to the C++ compiler  consists of all C++ files in the model source code folder (`*.cpp`, `*.h`), together with the C++ files generated by the OpenM++ compiler in Part 1.  Additional fixed C++ source code is also included, some in the OpenM++ distribution (in `OM_ROOT/include/omc`) and some in header files of teh C++ standard library.

The results of the C++ compilation are linked with libraries (standard C++ libraries and an ompp run-time support library) to create the model executable.  Because OpenM++ intergates with C++, it is possible to link in other components, eg a math library, or even a complete additional model written in a different language like Fortran.