[Home](home) > **CsvToDat Utility**

This topic documents the experimental OpenM++ `CsvToDat` utility.  `CsvToDat` creates Modgen-compatible .dat input files for parameters provided in csv or tsv format.

#### Topic contents
* [Introduction](#introduction)
* [Command arguments](#command-arguments)
* [Example](#example)

### Introduction

The `CsvToDat` utility is *Modgen-specific*.  It is only relevant for cross-compatible models, and only relevant for cross-compatible models where one or more parameters are supplied in `csv` or `tsv` format, formats which Modgen does not support.  Modgen only supports the Modgen-specific `.dat` format.

OpenM++ supports a number of parameter input formats described elsewhere in this wiki.  For example, values for the `RiskPaths` parameter `UnionDurationBaseline` can be specified in several `csv` formats such as a file named `UnionDurationBaseline.csv` with content like

````text
dim0,      dim1,     param_value
UO_FIRST,  "(-∞,1)", 0.0096017
UO_FIRST,  "[1,3)",  0.0199994
UO_FIRST,  "[3,5)",  0.0199994
UO_FIRST,  "[5,9)",  0.0213172
UO_FIRST,  "[9,13)", 0.0150836
UO_FIRST,  "[13,∞)", 0.0110791
UO_SECOND, "(-∞,1)", 0.0370541
UO_SECOND, "[1,3)",  0.0370541
UO_SECOND, "[3,5)",  0.012775
UO_SECOND, "[5,9)",  0.012775
UO_SECOND, "[9,13)", 0.0661157
UO_SECOND, "[13,∞)", 0.0661157
````

For a Modgen model, the parameter `UnionDurationBaseline` must be specified in `.dat` Modgen format, either in a stand-alone file with a name like `Param_UnionDurationBaseline.dat` or perhaps together with other parameters in a file with a name like `RiskPaths.dat`.  In either case, the content looks something like:

````cpp
parameters {
	 // Union Duration Baseline of Dissolution
	double	UnionDurationBaseline[UNION_ORDER][UNION_DURATION] = {
		0.0096017, (2) 0.0199994, 0.0213172, 0.0150836, 0.0110791, 
		(2) 0.0370541, (2) 0.012775, (2) 0.0661157, 
	};
};
````

The `CsvToDat` utility can be used to create, for each parameter supplied in csv or tsv format, a corresponding `dat` file for the Modgen version of a model.  OpenM++ ignores input files with prefix `modgen_`, so `CsvToDat` deliberately generates `.dat` files with that prefix.  That ensures that OpenM++ will not attempt to read two versions of the same parameter from two input files, which would result in a build error.  Continuing the example, `CsvToDat` would create a file named `modgen_UnionDurationBaseline.dat`.  `CsvToDat` will silently overwrite any existing version of a generated file like `modgen_UnionDurationBaseline.dat`.

 `CsvToDat` does not actually read and convert the `csv` file `UnionDurationBaseline.csv`.  Instead, `CsvToDat` notes that `UnionDurationBaseline` was specified in `csv` format by the presence of that file.  It then obtains the values of the parameter and its metadata (dimension names) from the published OpenM++ database for the model to construct the contents of the geherated file `modgen_UnionDurationBaseline.dat` (see above for what the generated contents look like).
 
 

[[back to topic contents]](#topic-contents)

### Command arguments

This subtopic describes the command line options of the `CsvToDat` utility.
`CsvToDat` is experimental, and options and behaviour may change in subsequent releases.

A complete list of options and arguments is displayed by issuing the command

`perl CsvToDat.pl -h`

````text
CsvToDat [-hkv] [long options...]
        -h --help               print usage message and exit
        -v --version            print version and exit
        --model STR             name of model
        --ompp_database STR     path of ompp database containing scenario
        --scenario_folder STR   path of scenario folder for generated dat
                                files
        -k --keep_tmp           keep temporary files in folder ./tmp_CsvToDat
        --verbose               verbose log output
````

The arguments `--model`, `--ompp_database`, and `--scenario_folder` are required.  See below for an example.
The `-k` argument is optional and does not affect the operation of `CsvToDat`.  Without this flag, `CsvToDat` tells the `dbcopy` utility to write metadata and parameters to a temporary folder which is deleted when `CsvToDat` completes.  This flag will instead place `dbcopy` output to a fixed subfolder named `./tmp_CsvToDat`.

[[back to topic contents]](#topic-contents)

### Example

The `CsvToDat` utility is supplied in Perl .pl form as well as a stand-alone executable `CsvToDat.exe` for the convenience of Windows users who may not have Perl installed.  The two function identically.



[[back to topic contents]](#topic-contents)

