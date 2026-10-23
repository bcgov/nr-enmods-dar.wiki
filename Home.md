# User Sessions
When a user logs into the system they are given an AUTH token, the expiry of this token is 5 minutes, after which the token will be invalidated and the user will need to sign back in. To avoid asking the user log in every 5 minutes, EDT uses refresh tokens. Every 30 seconds EDT will check if the AUTH token will expire in the next 60 seconds, if the result of that check is `true` then EDT will use the refresh token to extend the expiry of the AUTH token. The refresh token has an expiry of 30 minutes, however, if the user keeps performing actions on the application then they can have a valid session indefinitely. 

# Dashboard Screen
On the dashboard screen, a logged in user is able to search for uploaded files via a submitter agency or the submitter username (among other filters). If the logged in user a non-admin IDIR user, then, they will be able to see ALL IDIR users registered to EDT in the submitter username dropdown. Additionally, because IDIR users do not have an agency, they themselves are the agency, and so, a non-admin IDIR user will be able to see ALL agencies in the dropdown.

Furthermore, a non-admin BCeID user is logged in, then, they will ONLY see BCeID users that are in the same organization/agency as them. As for the submitter agency dropdown, it will have only one option and that would be the agency the logged in user is a member of.

Lastly, the above two cases DO NOT apply if the logged in user is an admin. In this case, they will be able to see ALL agencies and ALL users that have access to EDT.

Another point to note is that, when a user selects an agency from the submitter agency dropwdown, the submitter username dropdown WILL NOT auto filter the results. The opposite is also true -- choosing a user in the dropdown will not auto filter the agency dropdown.

# Validation
This section will go over some of the local validation rules that the import puts the file through when it is uploaded. It is a high-level description of the first step of the validation process. When looking at the code, all of these steps are in the function called `localValidation`. Additionally, EDT also splits the import file into an observation file which is then sent to the observations API for validation which is handled by AQS.

The importer parses the upload file and reads it row by row. For each row, the importer will do some simple validation checks for most of the fields, for example, ensure that the format for dates and numerical columns are correct, it will also check if mandatory fields have been entered. In addition to this, the importer will do some database look ups to ensure that the value entered is a valid value in AQS. The following columns are validated via a database look up (database table name next to the column name):

1. Observed property Id -> aqi_observed_properties
2. Result Unit -> aqi_units
3. Sampling Agency -> aqi_sampling_agency
4. Project -> aqi_project
5. Location Id -> aqi_locations
6. Preservative -> aqi_preservatives
7. Collection Method -> aqi_collection_methods
8. Medium -> aqi_mediums
9. Detection Conditions -> aqi_detection_conditions
10. Fraction -> aqi_sample_fractions
11. Data Classification -> aqi_data_classifications
12. Analyzing Agency -> aqi_laboratories
13. Analysis Method -> aqi_analysis_methods
14. Result Status -> aqi_result_status
15. Result Grade -> aqi_result_grade
16. Tissue Type -> aqi_tissue_types
17. Sampling Context Tags -> aqi_context_tags
18. Extended Attributes -> aqi_extended_attributes

From the 18 tables aforementioned, it is important to know that 3 of these tables are hardcoded as they do not have a corresponding list in AQS. An SQL script would need to be executed in order to update these tables to match what is accepted by AQS. The four tables are as follows:

1. Data Classification -> aqi_data_classifications
2. Preservative -> aqi_preservatives
3. Fraction -> aqi_sample_fractions

Along with these fields being validated by a database look up. The importer will also validate field visits and activities. What this means is that it will check if a field visit for that location already exists and if an activity already exists. The importer does this by making an API call to the AQS field visit and activity endpoints. The following is an overview of this process

1. Field Visits – 
_/v1/fieldvisits?samplingLocationIds=${locationGUID.samplingLocation.id}&start-startTime=${datePart}T00:00:00-08:00&end-startTime=${datePart}T23:59:59-08:00_
2. _/v1/fieldvisits?samplingLocationIds=${locationId}&start-startTime=${visitStartTime}&end-startTime=${visitStartTime} _

For every row, the importer is checking to see if any field visit exists for that given location at that given day. If there is field visit for that entire day, the importer will then call the API with the second URL to check if a field visit exits for that specific time. If a visit is found, this is considered a WARNING and the importer will allow the row to be passed.

1. Field Activity – /v1/activities?samplingLocationIds=${locationId}&fromStartTime=${observedDatTime}&toStartTime=${observedDateTime}&customId=${ActivityName}&activityTypes=${ActivityType}

The activity type is determined based on the data classification for the given record. The following is the mapping of the data classification to the activity type:
1. `VERTICAL_PROFILE` --> `SAMPLE_INTEGRATED_VERTICAL_PROFILE`
2. `FIELD_SURVEY` --> `FIELD_SURVEY`
3. `SURROGATE_RESULT` --> `SPIKE`

Note: `LAB` does NOT get the activity type and neither does `FIELD_RESULT`.

For every row, the importer is checking to see if any activities exist for that given location, at that given time, with that given name and for that activity type. If an activity exists this will be considered an ERROR and the file will be REJECTED. It is important to note that this check WILL NOT be done for FIELD_RESULTs as they are essentially observations. That being said, because the importer does not flag this as a duplicate record, if an upload file references and already existing FIELD_RESULT, then the upload file will overwrite the existing FIELD_RESULT data.

# Import
When inserting data into AQS, EDT handles different data classifications differently. Before getting into that, imperative to know that EDT will insert data in the following hierarchy:

> Field Visit --> Activity --> Specimen --> Observation

The data classification of `FIELD_RESULT` is the only one that DOES NOT require the insertion of an Activity. This is because in AQS, a `FIELD_RESULT` is essentially an Observation record. Furthermore, when the data classification is `VERTICAL_PROFILE` the importer will not insert a Specimen for it.

EDT is only responsible for creating the records for Visits, Activities and Specimens. As the file is parsed, EDT creates an Observation file which contains column ONLY associated to observations. When its time to import the observations, EDT will send that file to the `observationimport` API provided by AQS. This API call is responsible for creating the observation records in AQS. The API is built such that it will find the appropriate parent record for each observation and link the records to each other, this is done by the parameter `linkNewObservationsFieldVisits` being set to true in the API URL. However, because `FIELD_RESULTs` and `VERTICAL_PROFILEs` DO NOT have a parent activity, this causes problems where AQS' observation API will create field visits for them which will not be deleted by EDT as it is "blind" to them.

To avoid, having "extra" field visits that are not known to EDT, a validation rules has been implemented such that if the data classification is `FIELD_RESULT` or `VERTICAL_PROFILE` THEN the `Observed Date` MUST be the same as `Field Visit Start Time`.

Before the import is done, EDT generates activity names as per the data classification. EDT will assign the custom activity name ONLY if the data classification is `LAB`, `SURROGATE_RESULT`, `ACTIVITY_RESULT` or `FIELD_SURVEY`.

If the data classification is `FIELD_RESULT` or `VERTICAL_PROFILE` then EDT will blank out the activity name. When this happens, AQS will assign the generated activity a name (this only applies to `VERTICAL_PROFILE` as `FIELD_RESULT` is an observation record).

The section below will describe how the custom activity name is generated.

# Activity Names
General template for activity name:<br>
    `<User Supplied Activity Name><sep><QC Type><sep><Depth Upper><Hyphen><Depth Lower>m<sep><Medium><sep><Location ID><sep><Observed Datetime>`

## Case 1: Only Depth Lower is missing -- use Depth Upper
    `<User Supplied Activity Name><sep><QC Type><sep><Depth Upper>m<sep><Medium><sep><Location ID><sep><Observed Datetime>`

## Case 2: Only Depth Upper is missing -- use Depth Lower
    `<User Supplied Activity Name><sep><QC Type><sep><Depth Lower>m<sep><Medium><sep><Location ID><sep><Observed Datetime>`

## Case 3: Both Depths missing -- don't use depth at all
    `<User Supplied Activity Name><sep><QC Type><sep><Medium><sep><Location ID><sep><Observed Datetime>`

## Case 4: Activity name and Depths missing -- don't include any of those
    `<QC Type><sep><Medium><sep><Location ID><sep><Observed Datetime>`

## Case 5: All fields present
    `<User Supplied Activity Name><sep><QC Type><sep><Depth Upper><Hyphen><Depth Lower>m<sep><Medium><sep><Location ID><sep><Observed Datetime>`

# Data Pulldown/Refresh
In the validation section, the 14 tables that are not hard-coded are being populated and/or updated by a data pull down. Effectively, the importer calls the appropriate API provided by AQS to get all the data for that reference list and inserts it in the database table. This pulldown happens every hour and any **NEW** records created in that reference list will be added to the database table.

A caveat here is that, the hourly pull down **DOES NOT** account for list items that have been deleted in AQS. For example, if a user deletes an analysis method in AQS, the database table will not reflect that change, i.e., the analysis method will remain in the database table. Additionally, if the deleted analysis method is re-created, then the pull down will create that record. However, now there are two records for the same analysis method in the EDT database. This will cause some validation errors.

In order to avoid the desync between the EDT database and AQS reference lists, there is a maintenance window of 12am - 4am every day. In this maintenance window, when EDT is free (i.e., not processing any files), EDT will delete **ALL** the data in the 14 database tables and re-create them based on what is in AQS. Essentially, it is doing a data refresh to stay up-to-date with AQS.

The maintenance window is 4 hours long to give EDT enough time every day to perform the data refresh. If files are being processed during the window, then EDT will wait for the current file to finish, and, before going to the next file, it will do the data refresh. However, if a file takes a very long time and not completed by 4am, then the refresh will not commence and will be scheduled to run the next day. Similarly, during the maintenance window, before doing the refresh, EDT will do a health check on AQS. If AQS' health check fails, then EDT will keep polling the health check until it comes back as "safe". Only when the health check passes will EDT do the refresh. That said, if the health check keeps failing until 4am, the maintenance window will have passed and the refresh will not commence until the next day.

Lastly, if the data refresh begins smoothly without any delays is completed before the 4 hour time frame, then the process lock will be released AS SOON AS the refresh operation completes.

# EDT API
EDT offers an API that can be used instead of having to use the GUI. In order to get the API key, the user must ask an admin user to to create a key for them. The details on how an admin user can generate this API key can be found in the full user guide in section 6. 

At a high-level, a user can use this API similar to curl command or if wanted to call an AQS API directly. The URL for the API is `${EDTFrontEndURL}/api/v1/file_submissions_api_key` and in the request header, they must include the key-value pair of `x-api-key: ${apiKey}`. Additionally, the API takes as input a **SINGULAR** file (it can be .xlsx or .csv) and so, if the user wished to upload multiple files, they must write a script that can loop through a directory of files and call this API for each file individually.

The API has a usage limit which can be updated via an openshift environment variable (`API_KEY_RATE_LIMIT_PER_WINDOW`). This environment variable defines how many times an API can be used within a window. The reason for this is to prevent API users from overloading the system with file submissions. If an API user attempts to make a submission that exceeds the per window limit, they will be given an error message of `Rate limit exceeded`.

Currently the rate limit is 15 files per 5 minutes. In order to change the number of files allowed in the time window, the admin user can update the environment variable mentioned above. However, if they wish to update the time window itself, they will need to update the environment variable named `API_KEY_RATE_LIMIT_WINDOW_MINUTES`.

Note: The environment variables named here are stored as "Secrets" in the EDT openshift application.

## Generating API Token
Creating/Revoking/Viewing API key stats requires connecting to the database in the OpenShift environment. To connect to the database:
1. First get the password from the database: https://console.apps.silver.devops.gov.bc.ca/k8s/ns/b9dd81-test/secrets/nr-enmods-dar-test-database (there are two passwords here, they’re both the same so you can use either of them).
2. Navigate to here: https://console.apps.silver.devops.gov.bc.ca/k8s/ns/b9dd81-test/pods/nr-enmods-dar-test-bitnami-pg-0/terminal
3. Connect to the database: 
> Type in the command “psql -h localhost -U postgres -d postgres” 
> You’ll be prompted for the password, use the password from step 1 above 

Now that you are connected to the database, you can create, revoke, and view the keys by issuing SQL commands.

Use an insert script to create new API key (see below for an example). 
* The username is just a way to identify who is using the API.  It’s not mapped to anything, so you can use whatever you want. 
* The email address needs to be text 
* The organization name needs to be text 
* And the create/update user ids should be text (this is just for auditing, so best to use a name that identifies the person running the scripts). 

Example command: 
` INSERT INTO enmods.api_keys ( `
    `username, `
    `email_address, `
    `organization_name, `
    `create_user_id, `
    `update_user_id `
`) VALUES ( `
    `'myUserName', `
    `'user@mail.com', `
    `'myOrgname', `
    `'userCreationName', `
    `‘userCreationName’ `
`);` 

## Viewing API Keys
Use the following commands to view all the existing API keys:
`SELECT * FOM enmods.api_keys;`

## Revoking API Keys
To revoke a users API Key the admin must run the following command:
`UPDATE enmods.api_keys SET revoked_date = now(), enabled_ind = false, revoked_by = '{admin_user_name}', update_user_id = '{admin_user_name}' WHERE api_key_id = '{api_key_id};`

# Known Failure Conditions
There are a couple of conditions that may confuse the user about the behavior of EDT. This section will list each of those conditions and explain briefly what is going on.

## AQS API taking more than hour to respond. 
As described in the sections above, the importer generates an observation file which is then sent to the `api/v2/observationimports` API. Once that API has been called, the importer tries to do two things, the first is calling the `api/v2/observationimports/${obsImportGUID}/status` API to know whether or not the request was processed successfully. This API can return a response of `PENDING`, in which case, the importer will wait until this response includes the URL for the next API call. If the response has an attribute of the form `api/v2/observationimports/${obsImportGUID}/result`, the importer will continue its processing, i.e., reporting on any errors or updating the status of the file. 

Keeping this workflow in mind, there is a case where the observation API takes a long time to come back with a non `PENDING` response. When this happens, the file is "stuck" with the status `IN-PROGRESS` and will be stuck there for an indefinite amount of time. This causes the remaining files in the queue to be stuck as they need to wait for the previous file to complete processing. In order to prevent this, EDT has a timer for 1-hour. If the observation status API takes more than 1-hour to come back with a non `PENDING` response, then, EDT will stop calling the status API, delete all the field visits, activities and specimens that were created up to that point, set the status of the file to `REJECTED` and report back to the user. The error log for the file will say `Observation status check timed out after 1 hour. Please try again later`.

Doing this allows EDT to stop processing a file that is taking longer than usual and frees up the queue to process more files. The main reason for this workflow is to prevent the queue from getting stuck, however, the caveat here is that EDT will never know truly how long the AQS API took to process the observation file (it could be 61 minutes). By design, the observation import API inserts observations into AQS and if no parent records are found (specimens, activities or visits) then it will create those records. So, if the import API took more than an hour, EDT will rollback all the data and report that to the user. Although, because AQS is processing that request to import the observations, there is a possibility that all the data that was just deleted by EDT gets re-created when that observation import API finishes being processed. This can have a cascading effect to the other files in the queue if they reference the same visit or activity.

## Field Results being overwritten
When uploading data to an existing field visit, some of the children observations (FIELD RESULTS) get over written. This needs to be kept in mind when uploading FIELD_RESULT data. Before giving a description for why this happens it is important to know that in the local validation step, EDT will check for existing activities, it does this by calling the URL for activities described in the first section on this documentation. Additionally, field results do not have any parent activities and are tied to the field visit directly.

With knowing how activities are validated and the fact that field results do not get validated to check for existence EDT will not flag it as an error that the user uploaded file has duplicate data. So, the file passes validation, when it gets to importing the data, the observation API will overwrite any records that have been previously inserted by another file.

## SURROGATE_RESULTs causing partial uploads
There is a case in which EDT will consider that a file has duplicate data and will rollback the file and REJECT it. The issue arises when the import file has records with the data classification of `LAB` and `SURROGATE_RESULT`. In this case, the error message will look like `ERROR: Row XX: PartialUpload - Issued a rollback as a partial upload was detected. Cause of partial upload: The ID is already in use.`. This happens when the activity name for two results are the same as AQS does not allow for multiple activities with the same name. 

Referring to the section that provides details on how activity names are created, there is a case where the two names are identical for `LAB` and `SURROGATE_RESULT`. To avoid this error, users could do any of the following with their `SURROGATE_RESULT` records:

1. Make the QC Type for `SURROGATE_RESULT` `SPIKE` -- this is the preferred solution.
2. Add an additional string to the Activity Name column. For example, 'surrogate'.
3. Adjust the `Observed DateTime` by 1 minute.

All of these solutions allow EDT to create two activities one for the regular lab results and a second for the surrogate results which eliminates the duplication problem.

## AQS in poisoned state
There is a chance that when AQS is under heavy load it can get into a poisoned state. This poisoned state has been confirmed to be caused by multiple delete requests running concurrently. As a result of this poisoned state, EDT will begin to reject a lot of data and have some inconsistent behavior. 

The inconsistency is in how the error messages from AQS are reported back. During the poisoned state, the error messages are in a different format to what EDT is known to read, and, as a result, EDT will not be able to parse the error message. This means that there will be issues in formulating the error log file as well as generating the email that needs to be sent out. Ultimately, the user will not receive and email nor will they be able to download the log file.

# Notifications
After a file completes processing, the importer will send out a few email notifications. One email notification is sent out to the user who submitted the file and the other emails are sent out to each unique ministry contact listed in the import file. These emails are being sent from `enmodshelp@gov.bc.ca`.

At the end of the email body, the user is given the option to unsubscribe from receiving notifications. They may click on this link, and the importer will save their preference to not send the notification to them. These preferences can be seen via the `Notifications` tab on the `Admin Screen` or the `enmods.notifications` table in the database. For every email that is sent out, EDT will keep a record of the username, email and their preference (true/false). This is done so that an email is not sent out to a user that has opted to unsubscribe from the notifications. 

Once unsubscribed, they will not get any email notifications and the only way to turn on the notifications again is to contact an admin who can update this information from the admin page.

The email body is defined in the following functions in the `notifications.service.ts` file
1. `sendDataSubmitterNotification`
2. `sendContactNotification`

These two functions will help in changing the body of the email that is being sent out to the data submitter and to the ministry contacts.

As you will see, `sendContactNotification` makes a call to another function named `findMinistryEmail`, this is a helper functions which allows EDT to get the email address of the ministry contact that appears in the file. An important note here is that, emails will **ONLY** be sent out to those user that have been authorized to use EDT. Additionally, there is a case where the same user name (or first and last name) can be linked to an IDIR account and a BCeID account, in this case, EDT will find the users email that is associated to the IDIR account. In simpler terms, email notifications for listed ministry contacts are sent out to **ONLY** IDIR users that have been authorized to use EDT.

# System Admin Notes
The system admin should note that when adding new values (or editing existing ones) to the AQS references lists the "code" attribute of the new record should be in all caps and be delimited by underscores (if necessary). For example, if the record defines "mean" then the code attribute should be saved as "MEAN". Additionally, if the record defines "average depth" then the code attribute should be saved as "AVERAGE_DEPTH".

This is required only for the following references lists:
1. Detection Conditions
2. Data Classifications
3. Preservatives
4. Sample Fractions

Furthermore, when editing existing units or adding new ones to AQS, the system admin must ensure that the name field MUST include a hyphen. When EDT does the data refresh, it will look for this name field and split it at the hyphen, the value before the hyphen is stored in the database table (aqi_units) as the edt_unit column. This column is used to validate the units entered by the user. Essentially, this is done so that a data file can have units like m2 instead of m² saving the data submitter the effort of trying to add the superscripts. Thus, when adding/editing units, the "name" field in AQS would look like "m2 - Square metres".

# Cleaning Submission Lists
If admins wish to clean out the submissions list screen before major releases, they can do so by connecting to the database and updated the database table. Below you will find instructions on how to do this.

Before getting into the instructions, ensure that you have a database management tool installed on your workstation (DBeaver is recommended), along with this tool, you will need to ensure you have access to EDT in OpenShift ( https://console.apps.silver.devops.gov.bc.ca/k8s/cluster/projects/b9dd81-test ).

## Connecting to OpenShift Command-Line Tools
Once you have confirmed that you have access to OpenShift, please login and follow the images below for the next steps.

<img width="2552" height="516" alt="2026-02-24 08_50_25-secure - File Explorer" src="https://github.com/user-attachments/assets/1c308795-e3dd-4a6c-b27e-27138ac2c863" />

In the image above, notice that the project name is "b9dd81-test", this is the TEST instance for EDT. If you want to go to the PROD instance, then click on "Projects" and you should see an option for "b9dd81-prod". The option will only be visible IF you have access to it, so ensure you have access to TEST and PROD. 

Once you click on "Command Line Tools" it will take you to a new page, the image below shows the next steps.

<img width="2554" height="283" alt="image" src="https://github.com/user-attachments/assets/8bde29eb-ec30-4da8-a9da-aeb5b18f3e15" />

When you click on "Copy Command", it will take you to another page (see below). On this new page, click on "Display Token" and you will be shown the options as seen below. 

<img width="1575" height="349" alt="image" src="https://github.com/user-attachments/assets/7c2f9662-fca6-44d3-9991-49c680308fb5" />

Once you have copied this command, open a Terminal session on your machine and install the OC command line tools by following the instructions here: https://docs.okd.io/4.18/cli_reference/openshift_cli/getting-started-cli.html 

Once you have installed the OC command line tools, paste the command copied from the image above. When you paste the command you should be connected to openshift via the terminal, here you will be shown all the projects you have access to. If you wish to switch projects, run the command `oc project project-name`.

## Connecting to the database
For this documentation, we will consider EDT-TEST (b9dd81-TEST).
Run the following commands: 
1. oc get pods -- this will return 3 items, copy the name of the item which includes the work `bitnami` -- the name should be `nr-enmods-dar-test-bitnami-pg-0`
2. Once the name is copied, run copy and run this command: `oc port-forward nr-enmods-dar-test-bitnami-pg-0 5432:5432`

With the two commands above, you are able to connect to the database and can now establish a connection on DBeaver. See image below

<img width="1598" height="871" alt="image" src="https://github.com/user-attachments/assets/07bfc7da-695b-41bb-be0a-4a8a5c8cfb1a" />

Follow the image below to fill in the details.

<img width="846" height="621" alt="image" src="https://github.com/user-attachments/assets/8660e6f7-dfa6-4cb2-bc3b-0f92bfbeaede" />

Once everything has been filled in, click on "Finish" and you should be connected to the database. Once connected, you will see an entry for the connection on the left hand side of the DBeaver application. Right-click on the connect and select the option "SQL Editor" --> "Open SQL Script".

Now, you can run SQL commands in this script. For cleaning out the submission list screen, please paste the following command: 
`update enmods.file_submission set active_ind = false;`

To run the command, you can either press "Control + Enter" on your keyboard, or click on the orange play button.

# Downloading temporary Observation files
In order to "download" the temporary observation file for troubleshooting, follow the instructions below.

Follow the steps defined in the section: `Connecting to OpenShift Command-Line Tools`. Once you are connected to OpenShift in the terminal session. You can run the following commands to copy over a specific file. Note that in order to do this you will have to know the name of the file you wish to download. In the case of EDT this includes that GUID that is attached to the file so it may be a little challenging/confusing finding the right file.

1. `oc get pods` -- will list all the pods running for EDT. Copy the name for the backend pod, it should be something like `nr-enmods-dar-test-backend-c6bd55959-rqjx5`
2. `oc exec -it nr-enmods-dar-test-backend-c6bd55959-rqjx5 -- /bin/bash` -- this will connect you to the pod itself
3. `cd src/tempObsFiles` -- this will take you to the directory where the temporary files are stored
4. `ls -la` -- this will list all the files in the directory.
5. Find the correct file you wish to download, highlight the name with your mouse and press `Control+C` or `Command+C` to copy the name.
6. `exit` -- this will take you back 
7. `oc cp nr-enmods-dar-test-backend-c6bd55959-rqjx5:src/tempObsFiles/obs-EMS-LULU-4-2025-7f87c5c2-b477-49a6-90e9-8056e43dd757.csv ./Downloads/obsFile.csv` -- this command will copy the file from the `src/tempObsFiles` directory into your machines `Downloads` folder with the name `obsFile.csv`
> a. The general format for this command is `oc cp <pod-name-from-step-1>:<path-to-file-with-filename> <local-path-to-save-with-filename>`

Once you run step number 7, you can go to your downloads folder and the file will be there for you to view.

# Restarting EDT
If EDT seems to have a large queue and it looks like no files from the queue are being picked up for processing, a good place to begin diagnosing the issue would be to log into OpenShift and look at the logs.

Before doing this, the admin user must ensure that they have access to the EDT-openshift namespace in PROD. Once they have access, they can login and see the various information about the application.

When logged in, they can navigate to the "Workflows" tab on the left hand panel, here they will see two various options, the most import option here is "Deployments". When they go to Deployments, they will see an item for the frontend, backend and the database. Most of the time the issue would be found in the backend deployment. 

Clicking the backend deployment will take them to a new page where they will see metrics related to the backend. On this page, they can click the "Pods" tab and click the only item listed in the table. The Pod will have more detailed information and will allow the user to see the "Logs". In the logs they will be able to see exactly what is going on in EDT. It looks like its "stuck" then a quick way to get it un-stuck would be to go back to the backend deployment page. On this page they will see a blue circle and two arrows beside it:
* To stop the application, they click the arrow down and wait until it says "Scaled to 0"
* To start it again, they click the arrow up and wait until it says "Scaled to 1"
![alt](url)
<img width="1044" height="590" alt="Screenshot 2025-12-18 132828" src="https://github.com/user-attachments/assets/46580173-a7fd-4c20-8d01-27781011ef19" />
