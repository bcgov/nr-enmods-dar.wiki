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

From the 18 tables aforementioned, it is important to know that 4 of these tables are hardcoded as they do not have a corresponding list in AQS. An SQL script would need to be executed in order to update these tables to match what is accepted by AQS. The four tables are as follows:

1. Data Classification -> aqi_data_classifications
2. Preservative -> aqi_preservatives
3. Fraction -> aqi_sample_fractions

Along with these fields being validated by a database look up. The importer will also validate field visits and activities. What this means is that it will check if a field visit for that location already exists and if an activity already exists. The importer does this by making an API call to the AQS field visit and activity endpoints. The following is an overview of this process

1. Field Visits – 
_/v1/fieldvisits?samplingLocationIds=${locationGUID.samplingLocation.id}&start-startTime=${datePart}T00:00:00-08:00&end-startTime=${datePart}T23:59:59-08:00_
2. _/v1/fieldvisits?samplingLocationIds=${locationId}&start-startTime=${visitStartTime}&end-startTime=${visitStartTime} _

For every row, the importer is checking to see if any field visit exists for that given location at that given day. If there is field visit for that entire day, the importer will then call the API with the second URL to check if a field visit exits for that specific time. If a visit is found, this is considered a WARNING and the importer will allow the row to be passed.

1. Field Activity – /v1/activities?samplingLocationIds=${locationId}&fromStartTime=${observedDatTime}&toStartTime=${observedDateTime}&customId=${ActivityName} 

For every row, the importer is checking to see if any activities exist for that given location, at that given time, with that given name. If an activity exists this will be considered an ERROR and the file will be REJECTED. It is important to note that this check WILL NOT be done for FIELD_RESULTs as they are essentially observations. That being said, because the importer does not flag this as a duplicate record, if an upload file references and already existing FIELD_RESULT, then the upload file will overwrite the existing FIELD_RESULT data.


# Data Refresh
In the validation section, the 14 tables that are not hard-coded are being populated and/or updated by a data pull down. Effectively, the importer calls the appropriate API provided by AQS to get all the data for that reference list and inserts it in the database table. This pulldown happens every hour and any **NEW** records created in that reference list will be added to the database table.

A caveat here is that, the hourly pull down **DOES NOT** account for list items that have been deleted in AQS. For example, if a user deletes an analysis method in AQS, the database table will not reflect that change, i.e., the analysis method will remain in the database table. Additionally, if the deleted analysis method is re-created, then the pull down will create that record. However, now there are two records for the same analysis method in the EDT database. This will cause some validation errors.

In order to avoid the desync between the EDT database and AQS reference lists, there is another cron job that runs every night at 3am. This cron job is responsible for deleting **ALL** the data in the 14 database tables and re-creating them based on what is in AQS. Essentially, it is doing a data refresh to stay up-to-date with AQS.

Another caveat to the database pulldowns is that, both the hourly and nightly jobs check for a process lock. This process lock defines if EDT is busy with another process (for example, processing a file, deleting a file, hourly pull down or nightly pulldown). When the importer is busy with another process, a new process can never be started and it will be skipped until it can be run again.


# EDT API
EDT offers an API that can be used instead of having to use the GUI. In order to get the API key, the user must ask an admin user to to create a key for them. The details on how an admin user can generate this API key can be found in the full user guide in section 6. 

At a high-level, a user can use this API similar to curl command or if wanted to call an AQS API directly. The URL for the API is `${EDTFrontEndURL}/api/v1/file_submissions_api_key` and in the request header, they must include the key-value pair of `x-api-key: ${apiKey}`. Additionally, the API takes as input a **SINGULAR** file (it can be .xlsx or .csv) and so, if the user wished to upload multiple files, they must write a script that can loop through a directory of files and call this API for each file individually.

