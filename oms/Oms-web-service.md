### What is openM++ web-service

OpenM++ web-service (oms) is a JSON web-service written in Go and used from openM++ UI JavaScript.
Today most of popular development platforms (.NET, Java, Python, Perl, R, JavaScript, etc.) 
with only few lines of code allow to create HTTP client and send-receive JSON data. 
That makes integration with openM++ very easy. 

### How to start openM++ web-service

OpenM++ web-service does not required any installation. It can be run with default settings from command-line prompt.

To start openM++ web-service on Windows:
* download and unzip openM++ https://github.com/openmpp/main/releases/latest binaries into `C:\SomeDir\`
* run oms from command-line: 
```dos
C:
cd \SomeDir\openmpp_win_20190508\
bin\oms.exe -oms.ApiOnly
```
```
2017-12-19 12:14:22.0363 Model directory: models/bin
2017-12-19 12:14:22.0400 Starting at localhost:4040
2017-12-19 12:14:22.0402 To finish press Ctrl+C
```

To start openM++ web-service on Linux:
* download and unpack openM++, i.e.:
```bash
wget https://github.com/openmpp/main/releases/download/v1.2.0/openmpp_debian_20190508.tar.gz
tar xzf openmpp_debian_20190508.tar.gz
```
* run oms executable: 
```bash
cd openmpp_debian_20190508/
bin/oms -oms.ApiOnly
```
```
2017-12-19 12:14:22.0363 Model directory: models/bin
2017-12-19 12:14:22.0400 Starting at localhost:4040
2017-12-19 12:14:22.0402 To finish press Ctrl+C
```

### OpenM++ web-service configuration

Oms default configuration options can be overwritten by command-line arguments or ini-file.
For example:
```bash
oms -l :7070
oms -l :7070 -oms.ApiOnly
oms -oms.ApiOnly -oms.ModelDir ../some/dir
oms -oms.ApiOnly -OpenM.LogToConsole false -OpenM.LogToFile
oms -oms.ApiOnly -OpenM.LogToConsole false -OpenM.LogToFile -OpenM.LogUseDailyStamp
oms -ini oms.ini
```

Following options supported by oms:
```
-oms.Listen:        address to listen, default: localhost:4040
-l:                 address to listen (short form of -oms.Listen)
-oms.RootDir:       oms root directory, default: current directory
-oms.ModelDir:      models directory, if relative then must be relative to oms root directory, default: models/bin
-oms.ModelLogDir:   models log directory, if relative then must be relative to oms root directory, default: models/log
-oms.LogRequest:    if true then log HTTP requests
-oms.ApiOnly:       if true then API only web-service, no UI
-oms.MaxRowCount:   max number of rows to select for parameter or output table values, default: 100
-oms.Languages:     comma-separated list of supported UI languages
-oms.CodePage:      code page to convert source file into utf-8, e.g.: windows-1252
-oms.DoubleFormat:  format to convert float or double value to string, default: %.15g
-oms.MaxRunHistory: max number of model runs to keep in run list history, default: 100.
-oms.UrlSaveTo:     file path to save oms URL in form of: http://localhost:4040, if relative then must be relative to oms root directory
-oms.HomeDir:       user personal home directory, if relative then must be relative to oms root directory
-oms.AllowDownload  if true then allow download from user home sub-directory: home/out/download

-OpenM.OptionsFile:      path to ini-file
-ini:                    path to ini-file (short of -OpenM.OptionsFile)
-OpenM.LogToConsole:     if true then log to standard output, default: true
-v:                      if true then log to standard output (short of -OpenM.LogToConsole)
-OpenM.LogToFile:        if true then log to file
-OpenM.LogFilePath:      path to log file, default = current/dir/exeName.log
-OpenM.LogUseTs:         if true then use time-stamp in log file name
-OpenM.LogUsePid:        if true then use pid-stamp in log file name
-OpenM.LogUseDailyStamp: if true then use daily-stamp in log file name
-OpenM.LogSql:           if true then log sql statements into log file
```

There are many common options, e.g.: `-OpenM.LogToFile` which can be used with any openM++ executable: models, complier, dbcopy.
Please check [openM++ ini-files and command-line arguments](Model-Run-Options-and-ini-file) page.

*Note:*
*We recommend to use normal Windows command line cmd.exe. If you are using Windows PowerShell then it may be necessary to put "quotes" around command line options, e.g:*
```dos
oms.exe "-oms.ApiOnly"
```

Clients of oms web-service can retrieve configuration by calling [GET web-service configuration](Oms-API-GET-service-config].
Response to that call also contain environment variables which names started from `OM_CFG_` prefix.
For example openM++ UI uses following server variables:
```bash
OM_CFG_LOGIN_URL=/public/login_required.html
OM_CFG_LOGOUT_URL=/login?logout=true
OM_CFG_DEFAULT_RUN_TMPL=run.Win32.Debug.template.txt
```
*Note: values above are examples only.*

#### Oms as "pure" web-service vs "full" web-UI

By default `oms.exe` started in "full" web-UI mode. That means it handles web-service requests and web-UI content from `./html` sub-directory. 
If you want only "pure" web-service mode without UI then use:
```bash
oms -oms.ApiOnly
```

#### Oms directory structure and log options

Following directory structure expected by default:
```
./         -> oms "root" directory, by default it is current directory
    html/        -> web-UI directory with HTML, js, css, images...
    etc/         -> config files directory, contain template(s) to run models
    log/         -> recommended log files directory
    models/
          bin/  -> default model.exe and model.sqlite directory
          log/  -> default directory for models run log files
```

If `oms.exe` used for desktop UI, for example if it is started from IDE, or in other situations when user have an exclusive access to UI then it is recommend to use home directory for user personal settings, download model run results or input scenarios:
```
oms -oms.HomeDir models/home -oms.AllowDownload
```
Above command assume directory structure with `home` and `download` subfolders of `models`:
```
./         -> oms "root" directory, by default it is current directory
    html/        -> web-UI directory with HTML, js, css, images...
    etc/         -> config files directory, contain template(s) to run models
    log/         -> recommended log files directory
    models/
          bin/  -> default model.exe and model.sqlite directory
          log/  -> default directory for models run log files
	  home/ -> user personal home directory
	      out/download -> user directory for download files
```

If you don't have `html/` directory and don't want web-UI then:
```bash
oms -oms.ApiOnly
```

Configuration files `etc` directory is required only if you want to run models on MPI cluster, otherwise it's optional.

You can explicitly specify oms log files location, models and models log directory, ex.:
```bash
oms -oms.ModelDir /my-models -oms.ModelLogDir /my-models-log
```

If you want to use log file and no console messages:
```bash
oms -OpenM.LogToConsole=false -OpenM.LogToFile
oms -OpenM.LogToConsole=false -OpenM.LogFilePath log/oms.log
```

If you want to use "daily" log files:
```bash
oms -OpenM.LogUseDailyStamp -OpenM.LogToFile 
oms -OpenM.LogUseDailyStamp -OpenM.LogFilePath log/oms.log
```

### Arguments of web-service methods

Following arguments most often used in web-service methods:

#### :model - model digest or model name

Example of method:
```
GET /api/model/:model
```

Call example:
```
http://localhost:4040/api/model/f5024ac32c4e8abfc696a0f925141c95
http://localhost:4040/api/model/modelOne
```

Model can be identified by digest or by model name. It is recommended to use digest because it is uniquely identifies model. It is possible to use model name, which is more human readable than digest, but if there are multiple models with same name in database than result is undefined.

#### :run - model run or model task run

Example of method:
```
GET /api/model/:model/run/:run/status
GET /api/model/:model/task/:task/run-status/run/:run
```

Call example:
```
http://localhost:4040/api/model/modelOne/run/modelOne_first_run/status
http://localhost:4040/api/model/modelOne/run/d06f4a0a45a9514c22593025e489f933/status
http://localhost:4040/api/model/modelOne/task/taskOne/run-status/run/First Task Run
```

This argument is used to identify model run or modeling task run. 

Modeling task run can be identified by task run stamp or task run name. 

Model run can be identified by run digest or run stamp or run name. It is recommended to use run digest because it is uniquely identifies model run. Run stamp can be explicitly specified as command line option when you run the model. 
If run stamp not specified then it is automatically generated as timestamp string, ex.: 2016_08_17_21_07_55_123. 
It is also possible to use run name, which is more human readable than digest, but if there are multiple runs with same name in database than result is undefined.

#### :lang - language code

Example of method:
```
GET /api/model/:model/text/lang/:lang
```

Call example:
```
http://localhost:4040/api/model/modelOne/text/lang/EN
http://localhost:4040/api/model/modelOne/text/lang/en_US
```

Language code can be a model language (ex.: EN, FR) or any MIME language (see [BCP47](https://tools.ietf.org/html/bcp47)
or [RFC3282](https://tools.ietf.org/html/rfc3282)). If no language explicitly specified then `Accept-Language` header is used (supplied by browser). 

Result returned in best matched language supported by model. For example for en_US result is model language EN, if model supported EN language. 
If no such language then result is in default model language or can be empty.

#### :set - set of input data (a.k.a. workset)

Method examples:
```
GET  /api/model/:model/workset/:set/status
POST /api/model/:model/workset/:set/readonly/:val
```

Call examples:
```
http://localhost:4040/api/model/modelOne/workset/modelOne_set/status
curl -v -X POST http://localhost:4040/api/model/modelOne/workset/modelOne_set/readonly/1
```

Workset is a set of model input parameters (a.k.a. "scenario" input) and it used to run the model
Each model workset uniquely identified by name.

#### :task - modeling task

Method examples:
```
GET /api/model/:model/task/:task/text/lang=FR
```

Call examples:
```
http://localhost:4040/api/model/modelOne/task/taskOne/text
curl -v http://localhost:4040/api/model/modelOne/task/taskOne/text/lang=fr_CA
```

Modeling task consists of multiple input data sets (a.k.a. worksets or scenarios in Modgen).
Task can be used to run the model in batch mode.

#### :profile - set of key-value options

Method examples:
```
GET /api/model/:model/profile/:profile
POST /api/model/:model/profile/:profile/key/:key/value/:value
```

Call examples:
```
http://localhost:4040/api/model/modelOne/profile/modelOne
curl -v -X POST http://localhost:4040/api/model/modelOne/profile/m1/key/Parameter.StartingSeed/value/4095
```

Profile is a set of key-value options and it used to run the model.
Each profile uniquely identified by profile name.
Each profile can include multiple key-value options.

### Results of web-service methods

#### Run status

Model run status and task run status may contain one of the following values:
```
 i = initial state, not running yet
 p = run in progress
 w = task wait for additional input
 s = completed successfully
 x = completed by exit (reserved fro internal use)
 e = completed with error
```
**Important:** if model run failed with exception (e.g. database write exception) then status may not be updated and still `p=in progress`.

