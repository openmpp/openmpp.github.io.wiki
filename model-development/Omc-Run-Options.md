[Home](home) > [Model Development Topics](Model-Development-Topics) > **OpenM++ compiler arguments and options**

This topic documents the arguments and options of the OpenM++ compiler (omc).  These arguments and options are normally used indirectly by build system components shipped with OpenM++ for the supported development environments.

#### Related topics
* [Model Code](model-code)

#### Topic contents
* [Overview](#overview)

How to use CSV or TSV files for input parameters values
CSV (or TSV) file with dimension(s) and parameter value(s)
CSV or TSV files with IDs as dimension(s) items
CSV (or TSV) file with dimension(s) and multiple parameter sub-values
CSV or TSV files with IDs as dimension(s) items
CSV or TSV file with parameter values only

* [Omc ini-file options](#omc-ini-file-options)

### Overview

There are a number of options which control model compilation and publishing.  The most frequently used are:
* model name
* input directory containing model .ompp or .mpp source files
* input directory with model parameters (a.k.a. "scenario" .dat files or parameters .csv files)
* input scenario name

OpenM++ compiler (omc) gets run options in following order:
* as command line arguments
* from options ini-file
* use default values

Following options supported by omc command line:
* `-Omc.ModelName`     name/of/model/executable, e.g. RiskPaths
* `-Omc.ScenarioName`  name/of/base/scenario, e.g. Base, it can be list of names
* `-Omc.InputDir`      input/dir/to/find/source/files
* `-Omc.OutputDir`     output/dir/to/place/model/cpp_and_h_and_sql/files
* `-Omc.UseDir`        use/dir/with/ompp/files
* `-Omc.ParamDir`      input/dir/to/find/parameter/files/for/scenario, it can be list of directories
* `-Omc.FixedDir`      input/dir/to/find/fixed/parameter/files/
* `-Omc.CodePage`      code page for converting source files, e.g. windows-1252
* `-Omc.SqlDir`        sql/script/dir to create model SQLite database
* `-Omc.SqliteDir`     output directory to create model SQLite database
* `-Omc.SqlPublishTo`  create sql scripts to publish in `SQLite,MySQL,PostgreSQL,MSSQL,Oracle,DB2`, default: `SQLite`
* `-OpenM.IniFile`     some/optional/omc.ini
* `-Omc.TraceScanning` detailed tracing from scanner
* `-Omc.TraceParsing`  detailed tracing from parser
* `-Omc.MessageLanguage`    language to display output messages, default: user environment settings
* `-Omc.MessageFnc`     localized message functions, default: `LT,logMsg,logFormatted,WriteLogEntry,WarningMsg,ModelExit`
* `-Omc.SqlDir`         sql/script/dir to create SQLite database
* `-Omc.SqlPublishTo`   create sql scripts to publish in `SQLite,MySQL,PostgreSQL,MSSQL,Oracle,DB2`, default: `SQLite`

Or you can use short form of command line arguments:
* `-m` short form of `-Omc.ModelName`
* `-s` short form of `-Omc.ScenarioName`
* `-i` short form of `-Omc.InputDir`
* `-o` short form of `-Omc.OutputDir`
* `-u` short form of `-Omc.UseDir`
* `-p` short form of `-Omc.ParamDir`
* `-f` short form of `-Omc.FixedDir`
* `-ini` short form of `-OpenM.IniFile`

Each option has unique key string associated with it, i.e.: `Omc.InputDir`.
You can use this key to specify command line argument or as ini-file Section.Key entry. For example:
```
omc.exe -m RiskPaths -Omc.InputDir ../code -ini my-omc.ini
```
would compile model `RiskPaths` source files: `../code/*.ompp` and `../../code/*.mpp` with some other options specified through my-omc.ini file.

Omc do compile model source *.ompp and *.mpp files and create model.sqlite database with parameter values from *.odat, *.dat, *.csv, *.tsv and *.md files:
```
omc.exe -m RiskPaths -i ../code -s Default -p ../parameters/Default
```
Command above will read *.odat, *.dat, *.csv, *.tsv and *.md files from `../parameters/Default` directory and create `RiskPaths.sqlite`
database with `Default` input set of parameters (`Default` scenario).

It is possible to create multiple input sets of parameters (multiple scenarios) when you are building the model:
```
omc.exe -m RiskPaths -i ../code -s Default,Other -p ../parameters/Default,../parameters/other/dir
```
Above command will create two input sets of parameters:
* scenario `Default` from *.dat, *.odat, *.csv, *.tsv and *.md files in `../parameters/Default` directory
* scenario `Other` from *.csv, *.tsv and *.md files in `../parameters/other/dir`

Please notice: additional scenario directory can contain only CSV or TSV and Markdown files and not .dat or .odat files.

[[back to topic contents]](#topic-contents)

### How to use CSV or TSV files for input parameters values

You can use CSV or TSV files to supply input parameters for you model. For example, if RiskPaths model has `SeparationDurationBaseline`parameter:
```cpp
partition DISSOLUTION_DURATION	//EN Duration since union dissolution
{
  2, 6, 10, 15
};
..........
// Separation Duration Baseline of 2nd Formation
double	SeparationDurationBaseline[DISSOLUTION_DURATION] = {
  0.1995702, 0.1353028, 0.1099149, 0.0261186, 0.0456905
};
```
then you can supply parameter values from `RiskPaths/parameters/RiskPths.dat` or from `RiskPaths/parameters/SeparationDurationBaseline.csv`:
```
dim0,      param_value
"(-∞,2)",  0.1995702
"[2,6)",   0.1353028
"[6,10)",  0.1099149
"[10,15)", 0.0261186
"[15,∞)",  0.0456905
```
If parameter values are coming from CSV or TSV file then you can use Markdown file(s) to provide parameter value notes.
For example, `RiskPaths/parameters/SeparationDurationBaseline.EN.md`:
```
This is a parameter values for Separation Duration Baseline of 2nd Formation.

It is a test sample model and data may not be accurate.
```
and `RiskPaths/parameters/SeparationDurationBaseline.FR.md`:
```
**Translation below created by Google, please provide a proper French translation before publishing the model**

Il s'agit d'une valeur de paramètre pour la ligne de base de la durée de séparation de la 2e formation.

Il s'agit d'un modèle d'échantillon de test et les données peuvent ne pas être exactes.
```

Following rules applied to parameter CSV or TSV files:
* file name must same as parameter name, which is `SeparationDurationBaseline` in example above
* it can be parameter.csv with comma-separated values or parameter.tsv with tab-separated values
* if dimension item name or parameter value contains comma then it must be "quoted"
* header line of the file must contain dimension names and "param_value", for example: `dim0,otherDim,dim3,param_value`
* (optional) if parameter has multiple sub-values then header line must start with "sub_id" (see example below)
* if scenario directory contains some .dat file with parameter values and also ParameterName.csv then CSV values do override .dat values. That allow you to quickly adjust parameters values by simply dropping CSV files into scenario directory without changing any .dat files.

Following formats of CSV or TSV files supported:

* CSV (or TSV) file with dimension(s) and parameter value(s)
* CSV (or TSV) file with dimension(s) and multiple parameter sub-values
* CSV or TSV files with IDs as dimension(s) items
* CSV or TSV file with parameter values only, without dimensions

#### CSV (or TSV) file with dimension(s) and parameter value(s)

Dimension items must be supplied as item "names", similar to `partition DISSOLUTION_DURATION` above. Or take a look into another example of two-dimensional parameter:
```cpp
classification SEX //EN Sex
{
  FEMALE,
  MALE
};
range YEAR //EN Year
{
  2019,
  2021
};
............
double GenderByYearRatio[SEX][YEAR] = {
  0.1, (2)0.2, 0.5, 0.6, 0.7
};
```

GenderByYearRatio.csv file:
```
dim0,   dim1, param_value
FEMALE, 2019, 0.1
FEMALE, 2020, 0.2
FEMALE, 2021, 0.2
MALE,   2019, 0.5
MALE,   2020, 0.6
MALE,   2021, 0.7
```
* Line order in the file is not important and openM++ will sort it automatically.
* If there some line(s) are missing then parameter value will be a default for that parameter type, for example: 0.0.

#### CSV (or TSV) file with dimension(s) and multiple parameter sub-values

It can be used for uncertainty probabilistic analysis, file example:
```
sub_id, dim0,   dim1, param_value
 0,     FEMALE, 2019, 0.1
 0,     FEMALE, 2020, 0.2
 0,     FEMALE, 2021, 0.2
 0,     MALE,   2019, 0.5
 0,     MALE,   2020, 0.6
 0,     MALE,   2021, 0.7
 1,     FEMALE, 2019, 1.1
 1,     FEMALE, 2020, 1.2
 1,     FEMALE, 2021, 1.2
 1,     MALE,   2019, 1.5
 1,     MALE,   2020, 1.6
 1,     MALE,   2021, 1.7
...........
```
* Header line must start with "sub_id" in order to indicate presnse of sub values in parameter.csv file.
* Sub value id's can be any integer values, for example: -1, 0, 4, 8, 12, 42. It must be integer but does not need to be positive or sequential.
* Fist sub value id in CSV file considered as "default" sub value for that parameter.

#### CSV or TSV files with IDs as dimension(s) items

You can use dimension item ID instead of item names, for example SeparationDurationBaseline.id.csv:
```
dim0, param_value
0,    0.1995702
1,    0.1353028
2,    0.1099149
3,    0.0261186
4,    0.0456905
```

GenderByYearRatio.id.csv:
```
dim0, dim1, param_value
0,    0,    0.1
0,    1,    0.2
0,    2,    0.2
1,    0,    0.5
1,    1,    0.6
1,    2,    0.7
```
Please notice file naming convention: `ParameterName.id.csv` or `ParameterName.id.tsv`

#### CSV or TSV file with parameter values only

File conatin only paramete value(s) without dimensions, for example SeparationDurationBaseline.value.csv:
```
  0.1995702, 0.1353028, 0.1099149, 0.0261186, 0.0456905
```

GenderByYearRatio.value.csv:
```
  0.1, 0.2, 0.2,
  0.5,
  0.6, 0.7
```
* Please notice file naming convention: `ParameterName.value.csv` or `ParameterName.value.tsv`
* Parameter values order in the file is must be exactly the same as it is in .dat file.
* Also, similar to c++ initialization and parameter.dat file, it is not important how may values are or each line.

### Omc ini-file options

To specify name of ini-file you can use `-ini` or `-OpenM.IniFile` command line option. Please see [OpenM++ ini-file format](Ini-File-Format) to find out more.

Example of omc ini-file:

```ini
;
; This is an example of omc.ini options file
;

;
; Omc-specific options
;
[Omc]

;
; model name, it must be specified either on command line or here
; no default value
;
; ModelName = NewCaseBased

;
; input directory to get source .ompp or .mpp files to compile
; default = current directory
;
; InputDir = ./code

;
; output directory to place generated .cpp and .h files for the model
; default = current directory
;
; OutputDir = ./src

;
; use directory to resolve 'use' statements
; default = directory/of/omc.exe/../use/
;
; UseDir = ../../use

;
; name of default set of input parameters (a.k.a. base scenario data)
; it can be multiple names separated by comma or semicolon
;
; default = Default
;
; ScenarioName = Default
; ScenarioName = Default,Other,Test

;
; parameter directory to get source .dat or .csv files to publish a scenario
; it can be multiple directories separated by comma or semicolon
;
; default = Default
;
; ParamDir = ../parameters/Default
; ParamDir = ../parameters/Default,../parameters/Other/dir,../parameters/some/Test

;
; fixed directory to get source .dat files with fixed parameter values
; default = Fixed
;
; FixedDir = ../parameters/Fixed

;
; directory where common sql scripts located (used to create SQLite database)
; default = directory/of/omc.exe/../sql/
;
; SqlDir = ../../sql

;
; output directory to create model.sqlite database
; default: value of OutputDir (see above)
;
; SqliteDir = ./src

;
; database providers comma-separated list
; supported providers: SQLite,MySQL,PostgreSQL,MSSQL,Oracle,DB2
; default: SQLite
;
; SqlPublishTo = SQLite

;
; code page for converting source files into utf-8
; default on Linux: utf-8 (no conversion)
; default on Windows: current user code page, e.g.: windows-1252
;
; CodePage = windows-1252

; language to display output messages
; default: Windows Control Panel or Linux LANG
;
; messageLang = en-CA

;
; localized message functions
; first argument of the Function("const char * message",...) translated into other language
; by lookup in omc.message.ini where "message" = "translated message"
; default: LT,logMsg,logFormatted,WriteLogEntry,WarningMsg,ModelExit
;
; MessageFnc = LT,logMsg,logFormatted,WriteLogEntry,WarningMsg,ModelExit

;
; Common openM++ run options supported by omc
;
[OpenM]

;
; log settings:
; log can be enabled/disabled for 3 independent streams:
;   console         - cout stream
;   "last run" file - log file with specified name, truncated on every compiler run
;   "stamped" file  - log file with unique name, created for every compiler run
;
; "stamped" name produced from "last run" name by adding time-stamp and pid-stamp, i.e.:
;   omc.log => omc.2012_08_17_16_04_59_148.1234.log
;

LogToConsole     = true       ; log to console
LogNoMsgTime     = true       ; if true then do not prefix log messages with date-time
; LogToFile        = false    ; log to file
; LogToStampedFile = false    ; log to "stamped" file
; LogUseTimeStamp  = false    ; use time-stamp in log "stamped" file name
; LogUsePidStamp   = false    ; use pid-stamp in log "stamped" file name
; LogFilePath      = omc.log  ; log file path, default = current/dir/omc.log
; LogSql           = false    ; debug only: log sql statements (reserved, but not used by omc)

```

[[back to topic contents]](#topic-contents)
