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
bin\oms.exe
```
```
2022-09-14 15:51:30.477 Models directory:    models\bin
2022-09-14 15:51:30.565 HTML UI directory:   html
2022-09-14 15:51:30.567 Etc directory:       etc
2022-09-14 15:51:30.567 Oms instance name:   localhost_4040
2022-09-14 15:51:30.574 Listen at localhost:4040
2022-09-14 15:51:30.574 To start open in your browser: http://localhost:4040
2022-09-14 15:51:30.574 To finish press Ctrl+C
```

OpenM++ UI is a client of `oms` web-service, after above command you can open UI in browser at http://localhost:4040

To start openM++ web-service on Linux:
* download and unpack openM++, i.e.:
```bash
wget https://github.com/openmpp/main/releases/download/v1.2.0/openmpp_debian_20190508.tar.gz
tar xzf openmpp_debian_20190508.tar.gz
```
* run oms executable: 
```bash
cd openmpp_debian_20190508/
bin/oms
```
```
2022-09-14 15:51:30.477 Models directory:    models/bin
2022-09-14 15:51:30.565 HTML UI directory:   html
2022-09-14 15:51:30.567 Etc directory:       etc
2022-09-14 15:51:30.567 Oms instance name:   localhost_4040
2022-09-14 15:51:30.574 Listen at localhost:4040
2022-09-14 15:51:30.574 To start open in your browser: http://localhost:4040
2022-09-14 15:51:30.574 To finish press Ctrl+C
```

*Note:*
*We recommend to use normal Windows command line cmd.exe. If you are using Windows PowerShell then it may be necessary to put "quotes" around command line options, e.g:*
```dos
oms.exe "-oms.ApiOnly"
```
#### Oms as "pure" web-service vs "full" web-UI

By default `oms.exe` started in "full" web-UI mode. That means it handles web-service requests and web-UI content from `./html` sub-directory.
If you want only "pure" web-service mode without UI then use:
```bash
oms -oms.ApiOnly
```

### How to use oms: arguments of web-service methods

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

#### :task - modelling task

Method examples:
```
GET /api/model/:model/task/:task/text/lang=FR
```

Call examples:
```
http://localhost:4040/api/model/modelOne/task/taskOne/text
curl -v http://localhost:4040/api/model/modelOne/task/taskOne/text/lang=fr_CA
```

Modelling task consists of multiple input data sets (a.k.a. worksets or scenarios in Modgen).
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

### Oms web-service configuration

Oms default configuration options can be overwritten by command-line arguments or ini-file.
For example:
* listen from any host on port 7070:
```bash
oms -l :7070
```
* serve only API calls and not `html` for openM++ UI:
```bash
oms -oms.ApiOnly
```
* listen from localhost port 4044 only and read more oms run options from `oms.ini` file:
```bash
oms -l localhost:4044 -ini oms.ini
```
* models directory relative path is: `../some/dir`
```bash
oms -oms.ModelDir ../some/dir
```
* typical log settings for remote server: 
  * log user request
  * log into the file instead of cosole by default
  * log files rotation: create new log file every day
```bash
oms -l localhost:4044 -oms.LogRequest -OpenM.LogToConsole false -OpenM.LogToFile -OpenM.LogUseDailyStamp
```
* typical settings for model user in cloud:
  * allow user home directory with downloads and uploads
  * use model run jobs to manage back-end computational servers resources
```bash
oms -l localhost:4044 -oms.HomeDir models/home -oms.AllowDownload -oms.AllowUpload -oms.JobDir job
```
It is recommended to use `oms.ini` file to avoid long command lines, especially for cloud environment where you may want to combine log options and user options from two examples above.

#### Get and use oms web-service configuration

Clients of oms web-service can retrieve configuration by calling [GET web-service configuration](Oms-API-GET-service-config) or simply by open http://localhost:4040/api/service/config in the browser.
Response to that call may also contain client environment variables which names started from `OM_CFG_` prefix *(`oms` web-service does not use any of `OM_CFG_` environment variables, it only passes it to clients)*.

For example openM++ UI uses following server variables:
```bash
OM_CFG_LOGIN_URL=/public/login_required.html
OM_CFG_LOGOUT_URL=/login?logout=true
OM_CFG_DEFAULT_RUN_TMPL=run.Win32.Debug.template.txt
OM_CFG_INI_ALLOW=true
OM_CFG_INI_ANY_KEY=true
```
OpenM++ UI is using above variables as follow:
* `OM_CFG_LOGIN_URL` : display user login button linked to the URL
* `OM_CFG_LOGOUT_URL` : display user logout button linked to the URL
* `OM_CFG_DEFAULT_RUN_TMPL` : use this template to run the model, e.g.: to debug from IDE
* `OM_CFG_INI_ALLOW` : allow user to run the model with ini-file, e.g.: `RiskPaths.ini`
* `OM_CFG_INI_ANY_KEY` : allow to use model development options from ini-file

*Note: Model ini-files and model development options described at: [Model Run Options and ini file](Model-Run-Options-and-ini-file.md).*

#### Oms run options

Following options supported by oms:
```
-oms.Listen:        address to listen, default: localhost:4040
-l:                 address to listen (short form of -oms.Listen)
-OpenM.IniFile:     path to ini-file
-ini ini-file:      path to ini-file (short of OpenM.IniFile)
-oms.ApiOnly:       if true then API only web-service, no web UI
-oms.RootDir:       oms root directory, default: current directory
-oms.ModelDir:      models directory, if relative then must be relative to root directory, default: models/bin
-oms.ModelLogDir:   models log directory, if relative then must be relative to root directory: default: "models/log
-oms.HomeDir:       user personal home directory, if relative then must be relative to root directory
-oms.AllowDownload: if true then allow download from user home/io/download directory
-oms.AllowUpload:   if true then allow upload to user home/io/upload directory
-oms.HtmlDi:        front-end UI directory, if relative then must be relative to root directory, default: html
-oms.EtcDir:        configuration files directory, if relative then must be relative to oms root directory, default: etc
-oms.JobDir:        model run jobs directory, if relative then must be relative to root directory
-oms.Name:          oms instance name, used model run by jobs, automatically generated if empty
-oms.UrlSaveTo:     file path to save oms URL in form of: http://localhost:4040, if relative then must be relative to root directory
-oms.Languages:     comma-separated list of supported languages, default: en
-oms.CodePage:      code page to convert source file into utf-8, e.g.: windows-1252
-oms.DoubleFormat:  format to convert float or double value to string, default: %.15g
-oms.MaxRowCount:   max number of rows to return from read parameters or output tables, default: 100
-oms.MaxRunHistory: max number of model runs to keep in run list history, default: 1000

-OpenM.LogToConsole:     if true then log to standard output (default true)
-v:                      if true then log to standard output (short of OpenM.LogToConsole)
-OpenM.LogToFile:        if true then log to file
-OpenM.LogFilePath:      path to log file, default = current/dir/oms.log
-OpenM.LogUseDailyStamp: if true then use daily-stamp in log file name
-OpenM.LogUsePidStamp:   if true then use process id stamp in log file name
-OpenM.LogUseTimeStamp:  if true then use time-stamp in log file name
-OpenM.LogSql:           if true then log sql statements into log file
-oms.LogRequest:         if true then log HTTP requests
```

*There are many common options, e.g.: `-OpenM.LogToFile` which can be used with any openM++ executable: models, compiler, dbcopy and oms.*

#### Example of oms.ini

```
; This is a comment, started with ; semicolon
# This is a comment, started with # hash
; boolean options can be "true" or "false"

[oms]
Listen        = localhost:4040 # address to listen, default: localhost:4040
RootDir       =                # oms "root" directory, expected to have log subfolder
ModelDir      = models/bin     # models executable and model.sqlite directory, if relative then must be relative to oms root directory
ModelLogDir   = models/log     # models log directory, if relative then must be relative to oms root directory
HomeDir       = models/home    # user personal home directory, if relative then must be relative to oms root directory
AllowDownload = false          # if true then allow download from user home sub-directory: home/io/download
AllowUpload   = false          # if true then allow upload to user home sub-directory: home/io/upload
ApiOnly       = false          # if true then API only web-service, no web UI
HtmlDir       = html           # front-end web UI directory, if relative then must be relative to oms root directory
EtcDir        = etc            # configuration files directory, if relative then must be relative to oms root directory
JobDir        =                # jobs control directory, if empty then jobs control disabled
Name          =                # instance name, used for job control
UrlSaveTo     =                # file path to save oms URL, if relative then must be relative to oms root directory
LogRequest    = false          # if true then log HTTP requests
Languages     = en             # comma-separated list of supported languages
CodePage      =                # code page to convert source file into utf-8, e.g.: windows-1252
MaxRowCount   = 100            # max number of rows to return from read parameters or output tables
MaxRunHistory = 1000           # max number of model runs to keep in run list history
DoubleFormat  = %.15g          # format to convert float or double value to string, e.g. %.15g

; Log settings:
; log can be enabled/disabled for 3 independent streams:
;   console             - standard output
;   "current" log file  - log file with specified name, overwritten on every model run
;   "stamped" log file  - log file with unique name, created for every model run
;
; "stamped" name produced from "current" name by adding time-stamp and/or process-id-stamp, i.e.:
;   oms.log => oms.2012_08_17_16_04_59_148.123456.log
#
; LogUseDailyStamp creates new log file every day
; by default LogUseDailyStamp:
;   = false if log file disabled (default)
;   = false if "stamped" log file enabled
;   = true  if log file enabled and "stamped" log file disabled
;
[OpenM]
LogToConsole = true      # if true then log to standard output
LogToFile = false        # if true then log to file
LogFilePath = oms.log    # log file path, default = current/dir/exeName.log
LogUseTimeStamp = false  # if true then use time-stamp in log file name
LogUsePidStamp = false   # if true then use pid-stamp in log file name
LogUseDailyStamp = false # if true then use daily-stamp in log file name
LogSql = false           # if true then log sql statements into log file
```

### Oms directory structure: user home and jobs directories

Following directory structure expected by default:
```
./        -> oms "root" directory, by default it is current directory
    html/    -> web-UI directory with HTML, js, css, images...
    etc/     -> config files directory, contain template(s) to run models
    log/     -> recommended log files directory
    models/
          bin/  -> default model.exe and model.sqlite directory
          log/  -> default directory for models run log files
```

If you don't don't want web-UI or don't have `html` directory then start oms as:
```bash
oms -oms.ApiOnly
```

You can explicitly specify oms log files location, models and models log directory, e.g.:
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

#### User home directory

You can enable user home directory to store home directory for user personal settings, downloads of model model run results or upload input scenarios:
```
oms -oms.HomeDir models/home -oms.AllowDownload -oms.AllowUpload
```

Above command assume directory structure with `home`, `download` and `upload` sub-folders of `models`:
```
./        -> oms "root" directory, by default it is current directory
    html/    -> web-UI directory with HTML, js, css, images...
    etc/     -> config files directory, contain template(s) to run models
    log/     -> recommended log files directory
    models/
          bin/  -> default model.exe and model.sqlite directory
          log/  -> default directory for models run log files
          home/ -> user personal home directory
	          io/download  -> user directory for download files
              io/upload    -> user directory to upload files
```
*Note: openM++ `dbcopy` utility is required for download and upload, it must be located in the same directory where `oms` executable is.*

#### Model run jobs directories

If you want to have model runs queue, or using openM++ in cloud and want automatically scale up and down cloud resources, e.g. start and stop virtual machines for model runs then start `oms` with job control option:
```bash
oms -oms.JobDir job
```
Following directory structure expected:
```
./        -> oms "root" directory, by default it is current directory
    html/    -> web-UI directory with HTML, js, css, images...
    etc/     -> config files directory, contain template(s) to run models
    log/     -> recommended log files directory
    models/
          bin/  -> default model.exe and model.sqlite directory
          log/  -> default directory for models run log files
	      home/ -> user personal home directory
	            io/download  -> user directory for download files
                io/upload    -> user directory to upload files
    job/  -> model run jobs control directory
          job.ini   -> (optional) job control settings
          active/   -> active model run state files
          history/  -> model run history files
          queue/    -> model run queue files
          state/    -> jobs state and computational servers state files
               jobs.queue.paused  -> if such file exists then jobs queue is paused
```

### Model run jobs and auto scaling of cloud resources

Use `oms` jobs control abilities to organize model runs queue and, if required, automatically scale up down cloud resources, e.g.: start and stop virtual machines or nodes.

For example, if you want to have two users: Alice and Bob who are running models then start `oms` as:
```bash
bin/oms -l localhost:4050 -oms.RootDir alice -oms.Name alice -ini oms.ini
bin/oms -l localhost:4060 -oms.RootDir bob   -oms.Name bob   -ini oms.ini
```
Content of `oms.ini`:
```
[oms]
JobDir        = ../job
EtcDir        = ../etc
HomeDir       = models/home
AllowDownload = true
AllowUpload   = true
LogRequest    = true

[OpenM]
LogFilePath      = log/oms.log
LogToFile        = true
LogUseDailyStamp = true
LogToConsole     = false
```

Above assume following directory structure:
```
./    -> current directory
    bin/
        oms    -> oms web service executable, on Windows: `oms.exe`
        dbcopy -> dbcopy utility executable, on Windows: `dbcopy.exe`
    html/    -> web-UI directory with HTML, js, css, images...
    etc/     -> config files directory, contain template(s) to run models
    log/     -> recommended log files directory
    alice/   -> user Alice "root" directory
        models/
              bin/  -> Alice's model.exe and model.sqlite directory
              log/  -> Alice's directory for models run log files
	          home/ -> Alice's personal home directory
	              io/download  -> Alice's directory for download files
                  io/upload    -> Alice's directory to upload files
    bob/     -> user Bob "root" directory
        models/
              bin/  -> Bob's model.exe and model.sqlite directory
              log/  -> Bob's directory for models run log files
	          home/ -> Bob's personal home directory
	              io/download  -> Bob's directory for download files
                  io/upload    -> Bob's directory to upload files
    job/  -> model run jobs control directory, it must be shared between all users
          job.ini   -> (optional) job control settings
          active/   -> active model run state files
          history/  -> model run history files
          queue/    -> model run queue files
          state/    -> jobs state and computational servers state files
               jobs.queue.paused  -> if such file exists then jobs queue is paused
```
You don't have to follow that directory structure, it is flexible and can be customized through `oms` run options.

**Important:**

**Job directory must be in a SHARED location and accessible to all users who are using the same queue and the same computational resources (servers, nodes, clusters).**

You don't need to create OS users, e.g. Alice and Bob does not need a login accounts on your server (cloud, Active Directory, etc.). All you need is to setup some authentication mechanism and reverse proxy which would allow Alice to access `localhost:4050` and Bob `localhost:4060` on your front-end. Actual OS user can have any name, e.g. `oms`:
```bash
sudo -u oms OM_ROOT=/shared/alice bash -c 'source ~/.bashrc; bin/oms -l localhost:4050 -oms.RootDir alice -oms.Name alice -ini oms.ini &'
sudo -u oms OM_ROOT=/shared/bob   bash -c 'source ~/.bashrc; bin/oms -l localhost:4060 -oms.RootDir bob   -oms.Name bob   -ini oms.ini &'
```

#### Model runs queue and computational resources (servers, nodes, clusters)

By default `oms` assumes:
* all models are running on `localhost` server
* there are no limits on CPU cores or memory usage

**Example 1: Single server**

In order to change defaults you must create `job.ini` file in a `job` directory shared between all users, e.g.: between Alice and Bob.
If all users are sharing a single server `localhost` then job.ini can be:
```
[Common]
LocalCpu      = 8       ; localhost CPU cores limit, localhost limits are applied only to non-MPI jobs
LocalMemory   = 0       ; gigabytes, localhost memory limit, zero means no limits
```
You don't have to set memory limits until model run memory requirements are known.

CPU cores which are you limiting in `job.ini` does not need to be an actual cores. You can have 8 cores on your server and set `LocalCpu = 16` which allow 200% overload and may significantly slow down your server. Or if you set `LocalCpu = 4` then your models would be able to use only half of actual server cores. 

*Note: If you are using OpenMPI it may be a good idea to add `--oversubscribe --bind-to none` into `etc/` model run template file in order to avoid MPI models run failure or performance degradation.*

**Example 2: LAN: front-end server and back-end cluster of servers**

Exaple of local network (LAN) cluster:
* small front-end server with 4 cores
* 4 back-end servers: cpc-1, cpc-2, cpc-3, cpc-4 with 16 cores each

Servers are always powered on and you don't want top start and stop it automatically:
```
[Common]
LocalCpu      = 4       ; localhost CPU cores limit, localhost limits are applied only to non-MPI jobs
LocalMemory   = 0       ; gigabytes, localhost memory limit, zero means no limits
MpiMaxThreads = 8       ; max number of modelling threads per MPI process
MaxErrors     = 10      ; errors threshold for compute server or cluster

Servers   = cpc-1, cpc-2, cpc-3, cpc-4      ; computational servers or clusters

[cpc-1]
Cpu       = 16          ; default: 1 CPU core
Memory    = 0           ; zero means no limits

[cpc-2]
Cpu       = 16          ; default: 1 CPU core
Memory    = 0           ; zero means no limits

[cpc-3]
Cpu       = 16          ; default: 1 CPU core
Memory    = 0           ; zero means no limits

[cpc-4]
Cpu       = 16          ; default: 1 CPU core
Memory    = 0           ; zero means no limits

; OpenMPI hostfile
;
; cpm   slots=1 max_slots=1
; cpc-1 slots=2
; cpc-3 slots=4
;
[hostfile]
HostFileDir = models/log
HostName = @-HOST-@
CpuCores = @-CORES-@
RootLine = cpm slots=1 max_slots=1
HostLine = @-HOST-@ slots=@-CORES-@

; MS-MPI machinefile (on Windows with Microsoft MPI)
;
; cpm:1
; cpc-1:2
; cpc-3:4
;
; [hostfile]
; HostFileDir = models\log
; HostName = @-HOST-@
; CpuCores = @-CORES-@
; RootLine = cpm:1
; HostLine = @-HOST-@:@-CORES-@
```

Oms create MPI `hostfile` with back-end servers assigment for particular model run.
In order to use that `hostfile` you may want to modify model run template(s) in openM++ `etc/` directory, for example:
```
{{/*
oms web-service:
  Template to run modelName_mpi executable on Linux using OpenMPI

It is not recommended to use root process for modelling

Oms web-service using template for exec.Command(exeName, Args...):
  - skip empty lines
  - substitute template arguments
  - first non-empty line is a name of executable to run
  - each other line is a command line argument for executable

Arguments of template:
  ModelName string            // model name
  ExeStem   string            // base part of model exe name, usually modelName
  Dir       string            // work directory to run the model
  BinDir    string            // bin directory where model exe is located
  MpiNp     int               // number of MPI processes
  HostFile  string            // if not empty then path to hostfile
  Args      []string          // model command line arguments
  Env       map[string]string // environment variables to run the model

Example of result:

  mpirun --hostfile host.ini --bind-to none --oversubscribe -wdir models/bin -x key=value ./modelName_mpi -OpenM.LogToFile false

*/}}

mpirun
--bind-to
none
--oversubscribe
{{with .HostFile}}
--hostfile
{{.}}
{{end}}
{{with .Dir}}
-wdir
{{.}}
{{end}}
{{range $key, $val := .Env}}
-x
{{$key}}={{$val}}
{{end}}
{{.BinDir}}/{{.ExeStem}}_mpi
{{range .Args}}
{{.}}
{{end}}
```

**Example 3: Google cloud: front-end server and and auto scale of multiple back-end servers**

There is a small front-end server with 4 cores and 4 back-end servers: cpc-1, cpc-2, cpc-3, cpc-4 with 16 cores each.
You are using public cloud and want to pay only for actual usage of back end servers:
* server(s) must be started automatically when user (Alice or Bob) want to run the model;
* server(s) must stop after model run completed to reduce cloud cost

Scripts below are also avaliable at [our GitHub&#8599;](https://github.com/openmpp/other)

```
[Common]
LocalCpu      = 4       ; localhost CPU cores limit, localhost limits are applied only to non-MPI jobs
LocalMemory   = 0       ; gigabytes, localhost memory limit, zero means no limits
MpiMaxThreads = 8       ; max number of modelling threads per MPI process
MaxErrors     = 10      ; errors threshold for compute server or cluster
IdleTimeout   = 900     ; seconds, idle time before stopping server or cluster
StartTimeout  = 180     ; seconds, max time to start server or cluster
StopTimeout   = 180     ; seconds, max time to stop server or cluster

Servers   = cpc-1, cpc-2, cpc-3, cpc-4  ; computational servers or clusters

StartExe  = /bin/bash                  ; default executable to start server
StopExe   = /bin/bash                  ; default executable to stop server
ArgsBreak = -@-                        ; arguments delimiter in StartArgs or StopArgs line
                                       ; delimiter can NOT contain ; or # chars, which are reserved for # comments
                                       ; it can be any other delimiter of your choice, e.g.: +++
; StartArgs = ../etc/compute-start.sh    ; default command line arguments to start server, server name will be appended
; StopArgs  = ../etc/compute-stop.sh     ; default command line arguments to start server, server name will be appended

[cpc-1]
Cpu       = 16          ; default: 1 CPU core
Memory    = 0           ; zero means no limits
StartArgs = ../etc/compute-start-4.sh-@-us-zone-b-@-cpc-1
StopArgs  = ../etc/compute-stop-4.sh-@-us-zone-b-@-cpc-1

[cpc-2]
Cpu       = 16          ; default: 1 CPU core
Memory    = 0           ; zero means no limits
StartArgs = ../etc/compute-start-4.sh-@-us-zone-c-@-cpc-2
StopArgs  = ../etc/compute-stop-4.sh-@-us-zone-c-@-cpc-2

[cpc-3]
Cpu       = 16          ; default: 1 CPU core
Memory    = 0           ; zero means no limits
StartArgs = ../etc/compute-start-4.sh-@-us-zone-d-@-cpc-3
StopArgs  = ../etc/compute-stop-4.sh-@-us-zone-d-@-cpc-3

[cpc-4]
Cpu       = 16          ; default: 1 CPU core
Memory    = 0           ; zero means no limits
StartArgs = ../etc/compute-start-4.sh-@-us-zone-a-@-cpc-4
StopArgs  = ../etc/compute-stop-4.sh-@-us-zone-a-@-cpc-4

; OpenMPI hostfile
;
; cpm   slots=1 max_slots=1
; cpc-1 slots=2
; cpc-3 slots=4
;
[hostfile]
HostFileDir = models/log
HostName = @-HOST-@
CpuCores = @-CORES-@
RootLine = cpm slots=1 max_slots=1
HostLine = @-HOST-@ slots=@-CORES-@

; MS-MPI machinefile (on Windows with Microsoft MPI)
;
; cpm:1
; cpc-1:2
; cpc-3:4
;
; [hostfile]
; HostFileDir = models\log
; HostName = @-HOST-@
; CpuCores = @-CORES-@
; RootLine = cpm:1
; HostLine = @-HOST-@:@-CORES-@
```

Oms is using `StartExe` and `StartArgs` in order to start each server. On Linux result of above `job.ini` is:
```bash
/bin/bash etc/compute-start.sh cpc-1
```
On Windows you can use `cmd` or PowerShell in order to control servers. Related part of `job.ini` can look like:
```
StartExe  = cmd                         ; default executable to start server
StartArgs = /C-@-etc\compute-start.bat  ; default command line arguments to start server, server name will be appended
StopExe   = cmd                         ; default executable to stop server
StopArgs  = /C-@-etc\compute-stop.bat   ; default command line arguments to start server, server name will be appended

```
which result in following command to start server:
```
cmd /C etc\compute-start.bat cpc-1
```

Start and stop scripts can look like (Google cloud version):
```bash
#!/bin/bash
#
# start computational server, run as: 
#
# sudo -u $USER-NAME compute-start.sh host-name

srv_zone="us-zone-b"
srv_name="$1"

if [ -z "$srv_name" ] || [ -z "$srv_zone" ] ;
then
  echo "ERROR: invalid (empty) server name or zone: $srv_name $srv_zone"
  exit 1
fi

gcloud compute instances start $srv_name --zone $srv_zone
status=$?

if [ $status -ne 0 ];
then
  echo "ERROR $status at start of: $srv_name"
  exit $status
fi

# wait until MPI is ready

for i in 1 2 3 4; do

  sleep 10

  echo "[$i] mpirun -n 1 -H $srv_name hostname"

  mpirun -n 1 -H $srv_name hostname
  status=$?

  if [ $status -eq 0 ] ; then break; fi
done

if [ $status -ne 0 ];
then
  echo "ERROR $status from MPI at start of: $srv_name"
  exit $status
fi

echo "Start OK: $srv_name"
```

```bash
#!/bin/bash
#
# stop computational server, run as: 
#
# sudo -u $USER-NAME compute-stop.sh host-name

# set -e

srv_zone="us-zone-b"
srv_name="$1"

if [ -z "$srv_name" ] || [ -z "$srv_zone" ] ;
then
  echo "ERROR: invalid (empty) server name or zone: $srv_name $srv_zone"
  exit 1
fi

for i in 1 2 3 4 5 6 7; do

  gcloud compute instances stop $srv_name --zone $srv_zone
  status=$?

  if [ $status -eq 0 ] ; then break; fi

  sleep 10
done

if [ $status -ne 0 ];
then
  echo "ERROR $status at stop of: $srv_name"
  exit $status
fi

echo "Stop OK: $srv_name"
```

**Example 4: Azure cloud: front-end server and and auto scale of multiple back-end servers**

There is a small front-end server with 4 cores and 2 back-end servers: dc1, dc2 with 4 cores each.
You are using public cloud and want to pay only for actual usage of back end servers:
* server(s) must be started automatically when user (Alice or Bob) want to run the model;
* server(s) must stop after model run completed to reduce cloud cost

Scripts below are also avaliable at [our GitHub&#8599;](https://github.com/openmpp/other)

```
[Common]
LocalCpu      = 4     ; localhost CPU cores limit, localhost limits are applied only to non-MPI jobs
LocalMemory   = 0     ; gigabytes, localhost memory limit, zero means unlimited
MpiMaxThreads = 8     ; max number of modelling threads per MPI process
MaxErrors     = 10    ; errors threshold for compute server or cluster
IdleTimeout   = 900   ; seconds, idle time before stopping server or cluster
StartTimeout  = 90    ; seconds, max time to start server or cluster
StopTimeout   = 90    ; seconds, max time to stop server or cluster

Servers   = dc1, dc2     ; computational servers or clusters for MPI jobs

StartExe  = /bin/bash                       ; default executable to start server
StopExe   = /bin/bash                       ; default executable to stopt server
StartArgs = ../etc/az-start.sh-@-dm_group   ; default command line arguments to start server, server name will be appended
StopArgs  = ../etc/az-stop.sh-@-dm_group    ; default command line arguments to start server, server name will be appended

ArgsBreak = -@-                    ; arguments delimiter in StartArgs or StopArgs line
                                   ; delimiter can NOT contain ; or # chars, which are reserved for # comments
                                   ; it can be any other delimiter of your choice, e.g.: +++

[dc1]
Cpu    = 4    ; default: 1 CPU core
Memory = 0

[dc2]
Cpu    = 4    ; default: 1 CPU core
Memory = 0

; OpenMPI hostfile
;
; deb-11-tm  slots=1 max_slots=1
; deb-11-tc1 slots=2
; deb-11-tc1 slots=4
;
[hostfile]
HostFileDir = models/log
HostName    = @-HOST-@
CpuCores    = @-CORES-@
RootLine    = dm slots=1 max_slots=1
HostLine    = @-HOST-@ slots=@-CORES-@
```

Oms is using `StartExe` and `StartArgs` in order to start each server. On Linux result of above `job.ini` is similar to:
```bash
/bin/bash etc/az-start.sh dm_group dc1
```

Start and stop scripts can look like (Azure cloud version):
```bash
#!/bin/bash
#
# start Azure server, run as: 
#
# sudo -u $USER-NAME az-start.sh resource-group host-name

# set -e

res_group="$1"
srv_name="$2"

if [ -z "$srv_name" ] || [ -z "$res_group" ] ;
then
  echo "ERROR: invalid (empty) server name or resource group: $srv_name $res_group"
  exit 1
fi

# login

az login --identity
status=$?

if [ $status -ne 0 ];
then
  echo "ERROR $status from az login at start of: $res_group $srv_name"
  exit $status
fi

# Azure VM start 

az vm start -g "$res_group" -n "$srv_name"
status=$?

if [ $status -ne 0 ];
then
  echo "ERROR $status at: az vm start -g $res_group -n $srv_name"
  exit $status
fi

# wait until MPI is ready

for i in 1 2 3 4 5; do

  sleep 10

  echo "[$i] mpirun -n 1 -H $srv_name hostname"

  mpirun -n 1 -H $srv_name hostname
  status=$?

  if [ $status -eq 0 ] ; then break; fi
done

if [ $status -ne 0 ];
then
  echo "ERROR $status from MPI at start of: $srv_name"
  exit $status
fi

echo "Start OK: $srv_name"
```

```bash
#!/bin/bash
#
# stop Azure server, run as: 
#
# sudo -u $USER-NAME az-stop.sh resource-group host-name

# set -e

res_group="$1"
srv_name="$2"

if [ -z "$srv_name" ] || [ -z "$res_group" ] ;
then
  echo "ERROR: invalid (empty) server name or resource group: $srv_name $res_group"
  exit 1
fi

# login

az login --identity
status=$?

if [ $status -ne 0 ];
then
  echo "ERROR $status from az login at start of: $res_group $srv_name"
  exit $status
fi

# Azure VM stop

for i in 1 2 3 4; do

  az vm deallocate -g "$res_group" -n "$srv_name"

  if [ $status -eq 0 ] ; then break; fi

  sleep 10
done

if [ $status -ne 0 ];
then
  echo "ERROR $status at stop of: $srv_name"
  exit $status
fi

echo "Stop OK: $srv_name"
```


