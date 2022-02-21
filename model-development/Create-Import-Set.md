[Home](home) > [Model Development Topics](Model-Development-Topics) > **Create Import Set**

This topic contains detailed information about the OpenM++ `create_import_set` utility.  `create_import_set` creates a `zip` file suitable for upload to a downstream model.

#### Topic contents
* [Introduction and overview](#introduction-and-overview)
* **Windows** [Quick start](#windows-quick-start)
* **Linux or MacOS** [Quick start](#linux-or-macos-quick-start)
* [Arguments and Options](#arguments-and-options)
* [Restrictions](#restrictions)
* [Example](#example): Creating an OncoSim parameter set from an HPVMM model run

### Introduction and overview

A *downstream* model can use, as input, the output from a different *upstream* model.
By specializing functionality in two models rather than one, a two-model design can enable analyses which would be otherwise infeasible.  In particular, a time-based (interacting population) model can simulate a large population of simplified entities and feed statistical results downstream to a case-based model with more complex entities and events which simulate downstream consequences.  For example, an upstream model of an infectious disease can simulate the effects of vaccination and herd immunity using an interacting population of entities to project incidence of infection over time in response to a given vaccination roll-out.  That upstream model can feed aggregate results on incidence of infection to a more detailed downstream model with a non-interacting population which simulates health consequences, treatment, and costs.

In such a two-model design, the downstream model specifies parameters whose values can be supplied by the output tables of an upstream model.
This is done using the `import` statement in the source code of the downstream model.  For example, the `import` statement

```cpp
import IncidenceRatesHPV (HPVMM.IM_Incidence) sample_dimension=on;

```

in a downstream model (OncoSim) specifies that the input parameter `IncidenceRatesHPV` can be provided by the output table `IM_Incidence` of the upstream model named HPVMM.

Multiple output tables from an upstream model can supply values to multiple parameters in the downstream model, with each such linkage specified by an `import` statement in the downstream model.  For logical coherence, every such linked table from the *same run* of the upstream model needs to be used as input in the corresponding parameter in the downstream model.  For example, the upstream model HPVMM supplies 11 tables to 11 parameters in the downstream OncoSim model.  Each of those 11 output tables from a specific HPVMM run needs to be matched to the corresponding input parameter in OncoSim.

OpenM++ contains built-in functionality to propagate output tables from a run of an upstream model to the matching input parameters of a downstream model.  However, that functionality may not be accessible to an analyst depending on the computational environment and mode of work.  The `create_import_set` utility assists such analysts by building a parameter input set for the downstream model using a run of the upstream model.

[[back to topic contents]](#topic-contents)

### Windows Quick Start

#### Verify installation of `create_import_set` (Windows)

A Windows executable version of `create_import_set` is distributed with OpenM++ at `OM_ROOT/bin/create_import_set.exe`, where `OM_ROOT` stands for the OpenM++ installation directory.

To test installation and operation of `create_import_set`, open a command prompt, change the current directory to `OM_ROOT/bin`, and type the command

`create_import_set -v`

Output should be similar to the following:

`create_import_set version 1.0`

`create_import_set` is written in the Perl language, and distributed with OpenM++ at `OM_ROOT/Perl/create_import_set.pl`.  Examples in this topic may invoke `test_models` using the Perl interpreter from the `OM_ROOT/Perl` directory, eg

`perl create_import_set.pl -v`

On Windows, unless you have Perl and the required Perl components installed, invoke the executable version of `create_import_set` from the `OM_ROOT/bin` directory with a command like

`create_import_set -v`

[[back to topic contents]](#topic-contents)

### Linux or MacOS Quick Start

#### Verify installation of `create_import_set` (Linux, MacOS)

`create_import_set` is a Perl script distributed with OpenM++ at `OM_ROOT/Perl/create_import_set.pl`, where `OM_ROOT` stands for the OpenM++ installation directory.
To test installation and operation of `create_import_set`, open a command prompt, change the current directory to `OM_ROOT\Perl`, and type the command

`perl create_import_set.pl -v`

Output should be similar to the following:

`create_import_set version 1.0`

Depending on your operating system version and installation history, Perl may ask you to install missing Perl modules required by `create_import_set.pl`.
If so, it will name them explicitly when you invoke `create_import_set.pl`.
We do recommend to use `cpanm` for Perl modules installation. Typical scenario is:
```
cpan App::cpanminus              # initialize cpanm, if not done before

cpanm Getopt::Long::Descriptive
cpanm Capture::Tiny
cpanm Config::Tiny
cpanm File::Copy::Recursive
cpanm File::Which
```
Above list of modules can be different and depends on your current Perl configuration, and on the version of create_import_set.

[[back to topic contents]](#topic-contents)

### Arguments and Options

This subtopic describes the command line options and arguments of `create_import_set`.

A complete list of options is displayed by issuing the command

`perl create_import_set.pl -h`

Output should be similar to the following:

```text
create_import_set [-dhirsuv] [long options...]
        -h --help                  print usage message and exit
        -v --version               print version and exit
        -i STR --imports STR       path of model imports csv file
        -u STR --upstream STR      name of upstream model
        -d STR --downstream STR    name of downstream model
        -r STR --run STR           path of input zip of upstream model run
        -s STR --set STR           path of output zip of downstream model
                                   parameter set
        --verbose                  verbose log output
```

A value must be specified for the following arguments:

* [-i imports file](#-i-imports-file): The model imports csv file
* [-u upstream model name](#-u-upstream-model-name): The name of the upstream model 
* [-d downstream model name](#-d-downstream-model-name): The name of the downstream model 
* [-r input run file](#-r-run-file): The input upstream model run (a zip file)
* [-s output set file](#-s-set-file): The output downstream model set (a zip file)

https://github.com/openmpp/openmpp.github.io/wiki/create-import-set#-u-upstream-model-name

Each of these 4 arguments is described below.
Or jump to the [Worked Example](#example) for a concrete illustration.
  
#### -i imports file

The model imports `csv` file specified with `-i` contains information about each parameter in the downstream model which can be supplied by a table in an upstream model.  This file has a fixed structure.  The content is determined by the `import` statements in the source code of the downstream model.  A model imports file is generated by the OpenM++ compiler when the downstream model is built, with a path like `MODEL/ompp/src/model_imports.csv`.  If you do not build the model yourself, ask the model developer for a copy of this file.  An example extract of a generated `model_imports.csv` file follows (formatted as a table for readability):

parameter_name | parameter_rank | from_name | from_model_name |is_sample_dim
---------------|----------------|-----------|-----------------|-------------
HpvClearanceHazard | 3 |IM_ClearanceHazard | HPVMM | TRUE
HpvPersistentProportion | 2 | IM_PersistentProportion | HPVMM|TRUE
IncidenceRatesHPV | 7 | IM_Incidence | HPVMM | TRUE
...||||

[[back to arguments and options]](#arguments-and-options)  
[[back to topic contents]](#topic-contents)

#### -u upstream model name

A downstream model can be linked to more than one upstream model.  The `-u` option specifies which upstream model is to be used by `create_import_set` to create the parameter set for the downstream model.  Valid model names are in a column of the model imports file and come from the source code of the downstream model.  Continuing the example above, a valid upstream model name for that import file would be `-u HPVMM`.

[[back to arguments and options]](#arguments-and-options)  
[[back to topic contents]](#topic-contents)

#### -d downstream model name

The name of the downstream model is required and must match the name of a model in the target OpenM++ database.

[[back to arguments and options]](#arguments-and-options)  
[[back to topic contents]](#topic-contents)

#### -r Run file

The tables from an upstream model run are in a zip file downloaded previously using the OpenM++ UI.  The contents of the zip are identical to what's produced by the OpenM++ `dbcopy` utility.

[[back to arguments and options]](#arguments-and-options)  
[[back to topic contents]](#topic-contents)

#### -s Set file

The parameter set created by `create_import_set` is written to this file, which shouljd have a `.zip` extension.  The contents of the zip are similar to that used by the OpenM++ `dbcopy` utility for parameter sets.

[[back to arguments and options]](#arguments-and-options)  
[[back to topic contents]](#topic-contents)

### Restrictions

The following restrictions apply:

The input run zip must contain only a single run.

The upstream table dimensions must be named `Dim0`, `Dim1`, ...

Each imported table can contain only a single measure named `Value`.

The downstream target parameter dimensions must be named `Dim0`, `Dim1`, ...

For robustness, provide explicit names to dimensions in the upstream and downstream models to respect the name requirements.  For example, the upstream model could have a source code module `ExplicitNames.ompp` with content like:

```cpp
// Table IM_ClearanceHazard: Inter-model: Clearance hazard
//NAME IM_ClearanceHazard.Dim0 Dim0
//NAME IM_ClearanceHazard.Dim1 Dim1
//NAME IM_ClearanceHazard.VALUE Value

// Table IM_PersistentProportion: Inter-model: Persistent proportion
//NAME IM_PersistentProportion.Dim0 Dim0
//NAME IM_PersistentProportion.VALUE Value

// Table IM_Incidence: Inter-model: Incidence
//NAME IM_Incidence.Dim0 Dim0
//NAME IM_Incidence.Dim1 Dim1
//NAME IM_Incidence.Dim2 Dim2
//NAME IM_Incidence.Dim3 Dim3
//NAME IM_Incidence.Dim4 Dim4
//NAME IM_Incidence.Dim5 Dim5
//NAME IM_Incidence.VALUE Value
```

and the downstream model could have a source code module named `ExplicitNames.ompp` with content like:

```cpp
// Parameter HpvClearanceHazard: HPV infection clearance rates
//   from HPVMM Table IM_ClearanceHazard: Inter-model: Clearance hazard
//   leading dimension Dim0 is parameter set
//NAME HpvClearanceHazard.Dim0 Dim0
//NAME HpvClearanceHazard.Dim1 Dim1
//NAME HpvClearanceHazard.Dim2 Dim2

// Parameter HpvPersistentProportion: Proportion who cannot naturally clear HPV infection
//   from HPVMM Table IM_PersistentProportion: Inter-model: Persistent proportion
//   leading dimension Dim0 is parameter set
//NAME HpvPersistentProportion.Dim0 Dim0
//NAME HpvPersistentProportion.Dim1 Dim1

// Parameter IncidenceRatesHPV: Incidence rates of HPV
//   from HPVMM Table IM_Incidence: Inter-model: Incidence
//   leading dimension Dim0 is parameter set
//NAME IncidenceRatesHPV.Dim0 Dim0
//NAME IncidenceRatesHPV.Dim1 Dim1
//NAME IncidenceRatesHPV.Dim2 Dim2
//NAME IncidenceRatesHPV.Dim3 Dim3
//NAME IncidenceRatesHPV.Dim4 Dim4
//NAME IncidenceRatesHPV.Dim5 Dim5
//NAME IncidenceRatesHPV.Dim6 Dim6
```


[[back to topic contents]](#topic-contents)

### Example



[[back to topic contents]](#topic-contents)

