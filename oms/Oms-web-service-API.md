### Web-service methods arguments
```
:model   - model digest or model name 
:lang    - language code 
:run     - model run digest, run stamp or run name, modeling task run stamp or task run name 
:set     - name of workset (input set of model parameters)
:profile - profile name
:task    - modeling task
```
See more details at: [Arguments of web-service methods](Oms-web-service#arguments-of-web-service-methods).


### GET Model Metadata

#### [GET model list](Oms-API-GET-model-list)
    GET /api/model-list

#### [GET model list including text (description and notes)](Oms-API-GET-model-list-text)
    GET /api/model-list/text
    GET /api/model-list/text/lang/:lang

#### [GET model definition metadata](Oms-API-GET-model)
    GET /api/model/:model
    GET /api/model/:model/pack

#### [GET model metadata including text (description and notes)](Oms-API-GET-model-text)
    GET /api/model/:model/text
    GET /api/model/:model/text/lang/:lang
    GET /api/model/:model/pack/text
    GET /api/model/:model/pack/text/lang/:lang

#### [GET model metadata including text in all languages](Oms-API-GET-model-text-all)
    GET /api/model/:model/text-all


### GET Model Extras

#### [GET model languages](Oms-API-GET-lang-list)
    GET /api/model/:model/lang-list

#### [GET model language-specific strings](Oms-API-GET-word-list)
    GET /api/model/:model/word-list
    GET /api/model/:model/word-list/lang/:lang

#### [GET model profile](Oms-API-GET-model-profile)
    GET /api/model/:model/profile/:profile

#### [GET list of profiles](Oms-API-GET-model-profile-list)
    GET /api/model/:model/profile-list


### GET Model Run results metadata

#### [GET list of model runs](Oms-API-GET-run-list)
    GET /api/model/:model/run-list

#### [GET list of model runs including text (description and notes)](Oms-API-GET-run-list-text)
    GET /api/model/:model/run-list/text
    GET /api/model/:model/run-list/text/lang/:lang

#### [GET status of model run](Oms-API-GET-run-status)
    GET /api/model/:model/run/:run/status

#### [GET status of model run list](Oms-API-GET-run-status-list)
    GET /api/model/:model/run/:run/status/list

#### [GET status of first model run](Oms-API-GET-run-first-status)
    GET /api/model/:model/run/status/first

#### [GET status of last model run](Oms-API-GET-run-last-status)
    GET /api/model/:model/run/status/last

#### [GET status of last completed model run](Oms-API-GET-run-last-completed-status)
    GET /api/model/:model/run/status/last-completed

#### [GET model run metadata and status](Oms-API-GET-run)
    GET /api/model/:model/run/:run

#### [GET model run including text (description and notes)](Oms-API-GET-run-text)
    GET /api/model/:model/run/:run/text
    GET /api/model/:model/run/:run/text/lang/:lang

#### [GET model run including text in all languages](Oms-API-GET-run-text-all)
    GET /api/model/:model/run/:run/text-all


### GET Model Workset metadata: set of input parameters

#### [GET list of model worksets](Oms-API-GET-workset-list)
    GET /api/model/:model/workset-list

#### [GET list of model worksets including text (description and notes)](Oms-API-GET-workset-list-text)
    GET /api/model/:model/workset-list/text
    GET /api/model/:model/workset-list/text/lang/:lang

#### [GET workset status](Oms-API-GET-workset-status)
    GET /api/model/:model/workset/:set/status
    GET /api/model/:model/workset/:set

#### [GET model default workset status](Oms-API-GET-workset-default-status)
    GET /api/model/:model/workset/status/default

#### [GET workset including text (description and notes)](Oms-API-GET-workset-text)
    GET /api/model/:model/workset/:set/text
    GET /api/model/:model/workset/:set/text/lang/:lang

#### [GET workset including text in all languages](Oms-API-GET-workset-text-all)
    GET /api/model/:model/workset/:set/text-all


### Read Parameters, Output Tables or Microdata values
	
#### [Read parameter values from workset](Oms-API-Read-Workset-Parameter-value)
    POST /api/model/:model/workset/:set/parameter/value

#### [Read parameter values from workset (enum id's)](Oms-API-Read-Workset-Parameter-value-Ids)
    POST /api/model/:model/workset/:set/parameter/value-id

#### [Read parameter values from model run](Oms-API-Read-Run-Parameter-value)
    POST /api/model/:model/run/:run/parameter/value

#### [Read parameter values from model run (enum id's)](Oms-API-Read-Run-Parameter-value-Ids)
    POST /api/model/:model/run/:run/parameter/value-id

#### [Read output table values from model run](Oms-API-Read-Run-Output-table-value)
    POST /api/model/:model/run/:run/table/value

#### [Read output table values from model run (enum id's)](Oms-API-Read-Run-Output-table-value-Ids)
    POST /api/model/:model/run/:run/table/value-id

#### [Read output table calculated values from model run](Oms-API-Read-Run-Output-table-calculated-value)
    POST /api/model/:model/run/:run/table/calc

#### [Read output table calculated values from model run (enum id's)](Oms-API-Read-Run-Output-table-calculated-value-Ids)
    POST /api/model/:model/run/:run/table/calc-id

#### [Read output table values and compare model runs](Oms-API-Read-Run-Output-table-compare-runs)
    POST /api/model/:model/run/:run/table/compare

#### [Read output table values and compare model runs (enun id's)](Oms-API-Read-Run-Output-table-compare-runs-Ids)
    POST /api/model/:model/run/:run/table/compare-id

#### [Read microdata values from model run](Oms-API-Read-Run-Microdata-value)
    POST /api/model/:model/run/:run/microdata/value

#### [Read microdata values from model run (enum id's)](Oms-API-Read-Run-Microdata-value-Ids)
    POST /api/model/:model/run/:run/microdata/value-id

#### [Read aggregated microdata from model run](Oms-API-Read-Run-Microdata-aggregated)
    POST /api/model/:model/run/:run/microdata/calc

#### [Read aggregated microdata from model run (enum id's)](Oms-API-Read-Run-Microdata-aggregated-Ids)
    POST /api/model/:model/run/:run/microdata/calc-id

#### [Read  microdata run comparison](Oms-API-Read-Run-Microdata-compare-runs)
    POST /api/model/:model/run/:run/microdata/compare

#### [Read  microdata run comparison (enum id's)](Oms-API-Read-Run-Microdata-compare-runs-Ids)
    POST /api/model/:model/run/:run/microdata/compare-id


### GET Parameters, Output Tables or Microdata values

#### [GET parameter values from workset](Oms-API-GET-Workset-Parameter-value)
    GET /api/model/:model/workset/:set/parameter/:name/value
    GET /api/model/:model/workset/:set/parameter/:name/value/start/:start
    GET /api/model/:model/workset/:set/parameter/:name/value/start/:start/count/:count

#### [GET parameter values from model run](Oms-API-GET-Run-Parameter-value)
    GET /api/model/:model/run/:run/parameter/:name/value
    GET /api/model/:model/run/:run/parameter/:name/value/start/:start
    GET /api/model/:model/run/:run/parameter/:name/value/start/:start/count/:count

#### [GET output table expression(s) from model run](Oms-API-GET-Run-Output-Table-expressions)
    GET /api/model/:model/run/:run/table/:name/expr
    GET /api/model/:model/run/:run/table/:name/expr/start/:start
    GET /api/model/:model/run/:run/table/:name/expr/start/:start/count/:count

#### [GET output table calculated expression(s) from model run](Oms-API-GET-Run-Output-Table-calculated-expressions)
    GET /api/model/:model/run/:run/table/:name/calc/:calc
    GET /api/model/:model/run/:run/table/:name/calc/:calc/start/:start
    GET /api/model/:model/run/:run/table/:name/calc/:calc/start/:start/count/:count

#### [GET output table values and compare model runs](Oms-API-GET-Run-Output-Table-compare-runs)
    GET /api/model/:model/run/:run/table/:name/compare/:compare/variant/:variant
    GET /api/model/:model/run/:run/table/:name/compare/:compare/variant/:variant/start/:start
    GET /api/model/:model/run/:run/table/:name/compare/:compare/variant/:variant/start/:start/count/:count

#### [GET output table accumulator(s) from model run](Oms-API-GET-Run-Output-Table-accumulators)
    GET /api/model/:model/run/:run/table/:name/acc
    GET /api/model/:model/run/:run/table/:name/acc/start/:start
    GET /api/model/:model/run/:run/table/:name/acc/start/:start/count/:count

#### [GET output table all accumulators from model run](Oms-API-GET-Run-Output-Table-all-accumulators)
    GET /api/model/:model/run/:run/table/:name/all-acc
    GET /api/model/:model/run/:run/table/:name/all-acc/start/:start
    GET /api/model/:model/run/:run/table/:name/all-acc/start/:start/count/:count

#### [GET microdata values from model run](Oms-API-GET-Run-Microdata-value)
    GET /api/model/:model/run/:run/microdata/:name/value
    GET /api/model/:model/run/:run/microdata/:name/value/start/:start
    GET /api/model/:model/run/:run/microdata/:name/value/start/:start/count/:count

#### [GET aggregated microdata from model run](Oms-API-GET-Run-Microdata-aggregated)
    GET /api/model/:model/run/:run/microdata/:name/group-by/:group-by/calc/:calc
    GET /api/model/:model/run/:run/microdata/:name/group-by/:group-by/calc/:calc/start/:start
    GET /api/model/:model/run/:run/microdata/:name/group-by/:group-by/calc/:calc/start/:start/count/:count

#### [GET microdata run comparison](Oms-API-GET-Run-Microdata-compare)
    GET /api/model/:model/run/:run/microdata/:name/group-by/:group-by/compare/:compare/variant/:variant
    GET /api/model/:model/run/:run/microdata/:name/group-by/:group-by/compare/:compare/variant/:variant/start/:start
    GET /api/model/:model/run/:run/microdata/:name/group-by/:group-by/compare/:compare/variant/:variant/start/:start/count/:count


### GET Parameters, Output Tables or Microdata values as CSV

#### [GET csv parameter values from workset](Oms-API-GET-Workset-Parameter-csv-value)
    GET /api/model/:model/workset/:set/parameter/:name/csv
    GET /api/model/:model/workset/:set/parameter/:name/csv-bom

#### [GET csv parameter values from workset (enum id's)](Oms-API-GET-Workset-Parameter-csv-value-Ids)
    GET /api/model/:model/workset/:set/parameter/:name/csv-id
    GET /api/model/:model/workset/:set/parameter/:name/csv-id-bom

#### [GET csv parameter values from model run](Oms-API-GET-Run-Parameter-csv-value)
    GET /api/model/:model/run/:run/parameter/:name/csv
    GET /api/model/:model/run/:run/parameter/:name/csv-bom

#### [GET csv parameter values from model run (enum id's)](Oms-API-GET-Run-Parameter-csv-value-Ids)
    GET /api/model/:model/run/:run/parameter/:name/csv-id
    GET /api/model/:model/run/:run/parameter/:name/csv-id-bom

#### [GET csv output table expressions from model run](Oms-API-GET-Run-Output-Table-csv-expressions)
    GET /api/model/:model/run/:run/table/:name/expr/csv
    GET /api/model/:model/run/:run/table/:name/expr/csv-bom

#### [GET csv output table expressions from model run (enum id's)](Oms-API-GET-Run-Output-Table-csv-expressions-Ids)
    GET /api/model/:model/run/:run/table/:name/expr/csv-id
    GET /api/model/:model/run/:run/table/:name/expr/csv-id-bom

#### [GET csv calculated table expressions from model run](Oms-API-GET-Run-Output-Table-csv-calculated-expressions)
    GET /api/model/:model/run/:run/table/:name/calc/:calc/csv
    GET /api/model/:model/run/:run/table/:name/calc/:calc/csv-bom

#### [GET csv calculated table expressions from model run (enum id's)](Oms-API-GET-Run-Output-Table-csv-calculated-expressions-Ids)
    GET /api/model/:model/run/:run/table/:name/calc/:calc/csv-id
    GET /api/model/:model/run/:run/table/:name/calc/:calc/csv-id-bom

#### [GET csv model runs comparison table expressions](Oms-API-GET-Run-Output-Table-csv-compare-runs)
    GET /api/model/:model/run/:run/table/:name/compare/:compare/variant/:variant/csv
    GET /api/model/:model/run/:run/table/:name/compare/:compare/variant/:variant/csv-bom

#### [GET csv model runs comparison table expressions (enum id's)](Oms-API-GET-Run-Output-Table-csv-compare-runs-Ids)
    GET /api/model/:model/run/:run/table/:name/compare/:compare/variant/:variant/csv-id
    GET /api/model/:model/run/:run/table/:name/compare/:compare/variant/:variant/csv-id-bom

#### [GET csv output table accumulators from model run](Oms-API-GET-Run-Output-Table-csv-accumulators)
    GET /api/model/:model/run/:run/table/:name/acc/csv
    GET /api/model/:model/run/:run/table/:name/acc/csv-bom

#### [GET csv output table accumulators from model run (enum id's)](Oms-API-GET-Run-Output-Table-csv-accumulators-Ids)
    GET /api/model/:model/run/:run/table/:name/acc/csv-id
    GET /api/model/:model/run/:run/table/:name/acc/csv-id-bom

#### [GET csv output table all accumulators from model run](Oms-API-GET-Run-Output-Table-csv-all-accumulators)
    GET /api/model/:model/run/:run/table/:name/all-acc/csv
    GET /api/model/:model/run/:run/table/:name/all-acc/csv-bom

#### [GET csv output table all accumulators from model run (enum id's)](Oms-API-GET-Run-Output-Table-csv-all-accumulators-Ids)
    GET /api/model/:model/run/:run/table/:name/all-acc/csv-id
    GET /api/model/:model/run/:run/table/:name/all-acc/csv-id-bom

#### [GET csv microdata values from model run](Oms-API-GET-Run-Microdata-csv-value)
    GET /api/model/:model/run/:run/microdata/:name/csv
    GET /api/model/:model/run/:run/microdata/:name/csv-bom

#### [GET csv microdata values from model run (enum id's)](Oms-API-GET-Run-Microdata-csv-value-Ids)
    GET /api/model/:model/run/:run/microdata/:name/csv-id
    GET /api/model/:model/run/:run/microdata/:name/csv-id-bom

#### [GET csv aggregated microdata from model run](Oms-API-GET-Run-Microdata-csv-aggregated)
    GET /api/model/:model/run/:run/microdata/:name/group-by/:group-by/calc/:calc/csv
    GET /api/model/:model/run/:run/microdata/:name/group-by/:group-by/calc/:calc/csv-bom

#### [GET csv aggregated microdata from model run (enum id's)](Oms-API-GET-Run-Microdata-csv-aggregated-Ids)
    GET /api/model/:model/run/:run/microdata/:name/group-by/:group-by/calc/:calc/csv-id
    GET /api/model/:model/run/:run/microdata/:name/group-by/:group-by/calc/:calc/csv-id-bom

#### [GET csv microdata run comparison](Oms-API-GET-Run-Microdata-csv-compare)
    GET /api/model/:model/run/:run/microdata/:name/group-by/:group-by/compare/:compare/variant/:variant/csv
    GET /api/model/:model/run/:run/microdata/:name/group-by/:group-by/compare/:compare/variant/:variant/csv-bom

#### [GET csv microdata run comparison (enum id's)](Oms-API-GET-Run-Microdata-csv-compare-Ids)
    GET /api/model/:model/run/:run/microdata/:name/group-by/:group-by/compare/:compare/variant/:variant/csv-id
    GET /api/model/:model/run/:run/microdata/:name/group-by/:group-by/compare/:compare/variant/:variant/csv-id-bom


### GET Modeling Task metadata and task run history

#### [GET list of modeling tasks](Oms-API-GET-task-list)
    GET /api/model/:model/task-list

#### [GET list of modeling tasks including text (description and notes)](Oms-API-GET-task-list-text)
    GET /api/model/:model/task-list/text
    GET /api/model/:model/task-list/text/lang/:lang

#### [GET modeling task input worksets](Oms-API-GET-task-sets)
    GET /api/model/:model/task/:task/sets

#### [GET modeling task run history](Oms-API-GET-task-runs)
    GET /api/model/:model/task/:task/runs

#### [GET status of modeling task run](Oms-API-GET-task-run-status)
    GET /api/model/:model/task/:task/run-status/run/:run

#### [GET status of modeling task run list](Oms-API-GET-task-run-status-list)
    GET /api/model/:model/task/:task/run-status/list/:run

#### [GET status of modeling task first run](Oms-API-GET-task-first-run-status)
    GET /api/model/:model/task/:task/run-status/first

#### [GET status of modeling task last run](Oms-API-GET-task-last-run-status)
    GET /api/model/:model/task/:task/run-status/last

#### [GET status of modeling task last completed run](Oms-API-GET-task-last-completed-run-status)
    GET /api/model/:model/task/:task/run-status/last-completed

#### [GET modeling task including text (description and notes)](Oms-API-GET-task-text)
    GET /api/model/:model/task/:task/text
    GET /api/model/:model/task/:task/text/lang/:lang

#### [GET modeling task text in all languages](Oms-API-GET-task-text-all)
    GET /api/model/:model/task/:task/text-all


### Update Model Profile: set of key-value options
	
#### [PATCH create or replace profile](Oms-API-PATCH-replace-profile)
    PATCH /api/model/:model/profile

#### [DELETE profile](Oms-API-DELETE-profile)
    DELETE /api/model/:model/profile/:profile

#### [POST create or replace profile option](Oms-API-POST-replace-profile-option)
    POST /api/model/:model/profile/:profile/key/:key/value/:value

#### [DELETE profile option](Oms-API-DELETE-profile-option)
    DELETE /api/model/:model/profile/:profile/key/:key


### Update Model Workset: set of input parameters
	
#### [POST update workset read-only status](Oms-API-POST-update-workset-readonly)
    POST /api/model/:model/workset/:set/readonly/:readonly

#### [PUT create new workset](Oms-API-PUT-create-new-workset)
    PUT  /api/workset-create

#### [PUT create or replace workset](Oms-API-PUT-replace-workset)
    PUT /api/workset-replace

#### [PATCH create or merge workset](Oms-API-PATCH-merge-workset)
    PATCH /api/workset-merge

#### [DELETE workset](Oms-API-DELETE-workset)
    DELETE /api/model/:model/workset/:set

#### [POST delete multiple worksets](Oms-API-POST-delete-multiple-worksets)
    POST /api/model/:model/delete-worksets

#### [DELETE parameter from workset](Oms-API-DELETE-workset-parameter)
    DELETE /api/model/:model/workset/:set/parameter/:name

#### [PATCH update workset parameter values](Oms-API-PATCH-update-workset-parameter-value)
    PATCH /api/model/:model/workset/:set/parameter/:name/new/value

#### [PATCH update workset parameter values (enum id's)](Oms-API-PATCH-update-workset-parameter-value-Ids)
    PATCH /api/model/:model/workset/:set/parameter/:name/new/value-id

#### [PATCH update workset parameter(s) value notes](Oms-API-PATCH-update-workset-parameter-value-notes)
    PATCH /api/model/:model/workset/:set/parameter-text

#### [PUT copy parameter from model run into workset](Oms-API-PUT-copy-parameter-from-run)
    PUT /api/model/:model/workset/:set/copy/parameter/:name/from-run/:run

#### [PATCH merge parameter from model run into workset](Oms-API-PATCH-merge-parameter-from-run)
    PATCH /api/model/:model/workset/:set/merge/parameter/:name/from-run/:run

#### [PUT copy parameter from workset to another](Oms-API-PUT-copy-parameter-from-workset)
    PUT /api/model/:model/workset/:set/copy/parameter/:name/from-workset/:from-set

#### [PATCH merge parameter from workset to another](Oms-API-PATCH-merge-parameter-from-workset)
    PATCH /api/model/:model/workset/:set/merge/parameter/:name/from-workset/:from-set


### Update Model Runs
	
#### [PATCH update model run text (description and notes)](Oms-API-PATCH-update-run-text)
    PATCH /api/run/text

#### [DELETE model run](Oms-API-DELETE-run)
    DELETE /api/model/:model/run/:run

#### [POST delete model runs](Oms-API-POST-delete-runs)
    POST /api/model/:model/delete-runs

#### [PATCH update run parameter(s) value notes](Oms-API-PATCH-update-run-parameter-value-notes)
    PATCH /api/model/:model/run/:run/parameter-text


### Update Modeling Tasks
	
#### [PUT create or replace modeling task](Oms-API-PUT-replace-task)
    PUT  /api/task-new

#### [PATCH create or update modeling task](Oms-API-PATCH-merge-task)
    PATCH /api/task

#### [DELETE modeling task](Oms-API-DELETE-task)
    DELETE /api/model/:model/task/:task


### Run Models: run models and monitor progress
	
#### [POST a request to run the model](Oms-API-POST-run-the-model)
    POST /api/run

#### [GET state of current model run](Oms-API-GET-current-model-run-state)
    GET /api/run/log/model/:model/stamp/:stamp
    GET /api/run/log/model/:model/stamp/:stamp/start/:start/count/:count

#### [PUT stop model run](Oms-API-PUT-stop-model-run)
    PUT /api/run/stop/model/:model/stamp/:stamp


### Download model, model run results or input parameters

#### [GET download log file](Oms-API-GET-download-log-file)
    GET /api/download/log/file/:name

#### [GET all download log files for the model](Oms-API-GET-download-log-model)
    GET /api/download/log/model/:model

#### [GET all download log files](Oms-API-GET-download-log-all)
    GET /api/download/log-all

#### [GET download files tree](Oms-API-GET-download-file-tree)
    GET /api/download/file-tree/:folder

#### [POST initiate model download](Oms-API-POST-download-model-initiate)
    POST /api/download/model/:model
    POST /api/download/model/:model/lang/:lang

#### [POST initiate model run download](Oms-API-POST-download-model-run-initiate)
    POST /api/download/model/:model/run/:run
    POST /api/download/model/:model/run/:run/lang/:lang

#### [POST initiate model workset download](Oms-API-POST-download-model-workset-initiate)
    POST /api/download/model/:model/workset/:set
    POST /api/download/model/:model/workset/:set/lang/:lang

#### [DELETE download files](Oms-API-DELETE-download-files)
    DELETE /api/download/delete/:folder
    DELETE /api/download/start/delete/:folder

#### [DELETE all download files](Oms-API-DELETE-all-download-files)
    DELETE /api/download/delete-all
    DELETE /api/download/start/delete-all


### Upload model runs or worksets

#### [GET upload log file](Oms-API-GET-upload-log-file)
    GET /api/upload/log/file/:name

#### [GET all upload log files for the model](Oms-API-GET-upload-log-model)
    GET /api/upload/log/model/:model

#### [GET all upload log files](Oms-API-GET-upload-log-all)
    GET /api/upload/log-all

#### [GET upload files tree](Oms-API-GET-upload-file-tree)
    GET /api/upload/file-tree/:folder

#### [POST initiate model run upload](Oms-API-POST-upload-model-run-initiate)
    POST /api/upload/model/:model/run
    POST /api/upload/model/:model/run/:run
    POST /api/upload/model/:model/run/lang/:lang

#### [POST initiate workset upload](Oms-API-POST-upload-workset-initiate)
    POST /api/upload/model/:model/workset
    POST /api/upload/model/:model/workset/:set
    POST /api/upload/model/:model/workset/lang/:lang

#### [DELETE upload files](Oms-API-DELETE-upload-files)
    DELETE /api/upload/delete/:folder
    DELETE /api/upload/start/delete/:folder

#### [DELETE all upload files](Oms-API-DELETE-all-upload-files)
    DELETE /api/upload/delete-all
    DELETE /api/upload/start/delete-all


### Download and upload user files

#### [GET user files tree](Oms-API-GET-user-files-tree)
    GET /api/files/file-tree/:ext/path/:path
    GET /api/files/file-tree/:ext/path/
    GET /api/files/file-tree/:ext/path
    GET /api/files/file-tree/:ext/path?path=....

#### [POST upload to user files](Oms-API-POST-upload-to-user-files)
    POST /api/files/file/:path
    POST /api/files/file?path=....

#### [PUT create user files folder](Oms-API-PUT-create-user-files-folder)
    PUT /api/files/folder/:path
    PUT /api/files/folder?path=...

#### [DELETE file or folder from user files](Oms-API-DELETE-from-user-files)
    DELETE /api/files/delete/:path
    DELETE /api/files/delete?path=....

#### [DELETE all user files](Oms-API-DELETE-all-user-files)
    DELETE /api/files/delete-all


### User: manage user settings

#### [GET user views for the model](Oms-API-GET-user-view)
    GET /api/user/view/model/:model

#### [PUT user views for the model](Oms-API-PUT-user-view)
    PUT /api/user/view/model/:model

#### [DELETE user views for the model](Oms-API-DELETE-user-view)
    DELETE /api/user/view/model/:model


### Model run jobs and service state
	
#### [GET service configuration](Oms-API-GET-service-config)
    GET /api/service/config

#### [GET job service state](Oms-API-GET-service-state)
    GET /api/service/state

#### [GET disk usage state](Oms-API-GET-disk-use)
    GET /api/service/disk-use

#### [POST refresh disk space usage info](Oms-API-POST-service-refresh-disk-use)
    POST /api/service/disk-use/refersh

#### [GET state of active model run job](Oms-API-GET-job-active-state)
    GET /api/service/job/active/:job

#### [GET state of model run job from queue](Oms-API-GET-job-queue-state)
    GET /api/service/job/queue/:job

#### [GET state of model run job from history](Oms-API-GET-job-history-state)
    GET /api/service/job/history/:job

#### [PUT model run job into other queue position](Oms-API-PUT-job-queue-position)
    PUT /api/service/job/move/:pos/:job

#### [DELETE state of model run job from history](Oms-API-DELETE-job-history-state)
    DELETE /api/service/job/delete/history/:job
    DELETE /api/service/job/delete/history-all/:success


### Administrative: manage models and web-service state

#### [POST a request to refresh models catalog](Oms-API-POST-refresh-models-catalog)
    POST /api/admin/all-models/refresh

#### [POST a request to close models catalog](Oms-API-POST-close-models-catalog)
    POST /api/admin/all-models/close

#### [POST a request to close model database](Oms-API-POST-close-model-database)
    POST /api/admin/model/:model/close

#### [POST a request to delete the model](Oms-API-POST-model-delete)
    POST /api/admin/model/:model/delete

#### [POST a request to open database file](Oms-API-POST-open-database-file)
    POST /api/admin/db-file-open/:path

#### [POST a request to cleanup database file](Oms-API-POST-cleanup-database-file)
    POST /api/admin/db-cleanup/:path
    POST /api/admin/db-cleanup/:path/name/:name
    POST /api/admin/db-cleanup/:path/name/:name/digest/:digest
    POST /api/admin/db-cleanup/:path/lang/:lang

#### [GET the list of database cleanup logs](Oms-API-GET-list-of-database-cleanup-logs)
    GET /api/admin/db-cleanup/log-all

#### [GET database cleanup log file](Oms-API-GET-database-cleanup-log)
    GET /api/admin/db-cleanup/log/:name

#### [POST a request to copy model from the library](Oms-API-POST-copy-model)
    POST /api/admin/copy-model
    POST /api/admin/copy-model/lang/:lang
    POST /api/admin/copy-model/:path
    POST /api/admin/copy-model/:path/lang/:lang

#### [GET the list of copy model logs](Oms-API-GET-list-of-copy-model-logs)
    GET /api/admin/copy-model/log-all

#### [GET copy model log file](Oms-API-GET-copy-model-log)
    GET /api/admin/copy-model/log/:name

#### [POST a request to pause model run queue](Oms-API-POST-jobs-pause)
    POST /api/admin/jobs-pause/:pause

#### [PUT a request to shutdown web-service](Oms-API-PUT-shutdown-service)
    PUT /shutdown


### Global Administrator: manage all web-services

#### [POST a request to pause all queues of model runs](Oms-API-POST-all-jobs-pause)
    POST /api/admin-all/jobs-pause/:pause

#### [GET all jobs state and resources usage](Oms-API-GET-all-jobs-state)
    GET /api/admin-all/state

#### [GET any active job state](Oms-API-GET-any-active-job-state)
    GET /api/admin-all/job/active/user/:user/stamp/:stamp/state

#### [GET any active job log file](Oms-API-GET-any-active-job-log)
    GET /api/admin-all/job/active/user/:user/stamp/:stamp/log

#### [GET any queue job state](Oms-API-GET-any-queue-job-state)
    GET /api/admin-all/job/queue/user/:user/stamp/:stamp/state

#### [PUT remove any job from the queue](Oms-API-PUT-any-queue-job-stop)
    PUT /api/admin-all/run/stop/queue/user/:user/stamp/:stamp

#### [GET past jobs files tree](Oms-API-GET-past-file-tree)
    GET /api/admin-all/job/past/file-tree

#### [GET past job state](Oms-API-GET-past-job-state)
    GET /api/admin-all/job/past/folder/:path/user/:user/stamp/:stamp/state

#### [GET past job log file](Oms-API-GET-past-job-log)
    GET /api/admin-all/job/past/folder/:path/user/:user/stamp/:stamp/log
