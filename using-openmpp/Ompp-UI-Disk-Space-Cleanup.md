[Home](home) > **UI: Disk space usage and cleanup**

[OpenM++ UI](Ompp-UI-User-Interface) > **Disk space usage and cleanup**

This topic shows functionality of the OpenM++ UI through annotated screenshots.
The UI can also be explored by hovering over elements to display short descriptions.

It is a common practice to set a limit (quota) on storage space for cloud users.
If your models data exceeded storage quota then you no longer able to run the models or upload input scenarios until cleanup is done.

![OpenM++ UI: View and cleanup storage space](./images/ompp_ui/disk_use/omppUI_disk_use_1_2024-12-19.png "OpenM++ UI: View and cleanup storage space")

In order to cleanup storage space please do:
* delete the models which you are not planning to use
* delete old files in Downloads and Uploads cloud folders
* delete old model runs
* delete old input scenarios
* reduce size of your model database file(s) as described below

It is important to remove old model runs and scenarios first and only after that click on "Cleanup Database" button.
If you have not deleted anything from the model database then cleanup may not be able to reduce the size of your database file.

As first step you should close database file:

![OpenM++ UI: Close model database](./images/ompp_ui/disk_use/omppUI_disk_use_2_db_close_2024-12-19.png "OpenM++ UI: Close model database")


After model database is closed you can click on Cleanup database button.
Cleanup may take a few minutes or multiple hours, depending on your model and number of runs remaining in the database.

![OpenM++ UI: Start database cleanup](./images/ompp_ui/disk_use/omppUI_disk_use_3_start_cleanup_2024-12-19.png "OpenM++ UI: Start database cleanup")

![OpenM++ UI: Database cleanup in progress](./images/ompp_ui/disk_use/omppUI_disk_use_4_progress_cleanup_2024-12-19.png "OpenM++ UI: Database cleanup in progress")


You can examine database cleanup log file for details or errors:

![OpenM++ UI: Database cleanup log files](./images/ompp_ui/disk_use/omppUI_disk_use_5_cleanup_log_2024-12-19.png "OpenM++ UI: database cleanup log files")


After cleanup is completed you need to click on Open database file button in order to use the model:

![OpenM++ UI: Open model database file](./images/ompp_ui/disk_use/omppUI_disk_use_6_db_open_2024-12-19.png "OpenM++ UI: Open model database file")
