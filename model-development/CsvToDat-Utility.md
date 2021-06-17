[Home](home) > **CsvToDat Utility**

This topic documents the experimental OpenM++ `CsvToDat` utility.  `CsvToDat` creates Modgen-compatible .dat input files for parameters provided in csv or tsv format.

#### Topic contents
* [Introduction](#introduction)
* [Command arguments](#command-arguments)
* [Example](#example)

### Introduction

The `CsvToDat` utility is *Modgen-specific*.  It is only relevant for cross-compatible models, and only relevant for cross-compatible models where one or more parameters are supplied in `csv` or `tsv` format, formats which Modgen does not support.  Modgen only supports the Modgen-specific `.dat` format.

OpenM++ supports a number of parameter input formats described elsewhere in this wiki.  For example, values for the `RiskPaths` parameter `UnionDurationBaseline` can be specified in `csv` format in a file named `UnionDurationBaseline.csv`, with content like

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

It could also be specified in one of several other csv formats, described elsewhere in this wiki.

For a Modgen model, the parameter `UnionDurationBaseline` must be specified in `.dat` Modgen format, either in a stand-alone file with a name like `UnionDurationBaseline.dat` or together with other parameters in a file with `.dat` extension such as `RiskPaths.dat`.  In either case, the content looks something like:

````cpp
parameters {
	 // Union Duration Baseline of Dissolution
	double	UnionDurationBaseline[UNION_ORDER][UNION_DURATION] = {
		0.0096017, (2) 0.0199994, 0.0213172, 0.0150836, 0.0110791, 
		(2) 0.0370541, (2) 0.012775, (2) 0.0661157, 
	};
};
````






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

*=== under construction ===*

[[back to topic contents]](#topic-contents)

### Example

*=== under construction ===*

[[back to topic contents]](#topic-contents)

