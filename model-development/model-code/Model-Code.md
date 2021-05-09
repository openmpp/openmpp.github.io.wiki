## This page is under construction

This page contains general information about the source code of OpenM++ models, with links to more specific topics.

### OpenM++ language and C++

OpenM++ models are written in two languages: the OpenM++ language and the C++ language.  The OpenM++ language portions of a model's source code specify the *declarative* aspects of a model, for example the model's classifications, parameters, entities, attributes, events, and tables.  The C++ language portions of a model's source code specify the *procedural* aspects of a model, for example statements which change an entity's attributes when an event occurs in the simulation.

### Model code folder and model source files

The source code of an OpenM++ model is in one or more source code files located in a the single model code folder, eg 'Alpha2/code' for the Alpha2 model.  Each source code file has an extension which determines its language and role when the model is built.

- '*.h' C++ header files included by other source files in the model code folder.
- '*.cpp' C++ source code files, can also contain OpenM++ source code
- '*.mpp' OpenM++ source code files, can also contain C++ source code
- '*.ompp' OpenM++ source code, can also contain C++ source code (ignored by Modgen)
- 'modgen_*.ompp' Modgen source code, can also contain C++ source code (ignored by OpenM++)

By convention, some model source files have fixed names in an OpenM++ model code folder.

### The model build process


The source code for a model is contained in a single directory 

### Model source code

content to follow

content to follow

### The OpenM++ language


### The OpenM++ API


### Model source code and the IDE

content to follow
