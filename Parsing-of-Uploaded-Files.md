# File Parsing and Validation Service Overview
The [FileParseValidateService](https://github.com/bcgov/nr-enmods-dar/blob/main/backend/src/file_parse_and_validation/file_parse_and_validation.service.ts) is responsible for validating, parsing, and importing observation files into the EnMoDS system. It handles both CSV and XLSX formats, ensuring that incoming data meets business and technical requirements before being processed and stored.

## File Headers 

FileHeaders
The system expects incoming files to match a strict set of headers. These headers represent all required and optional fields for observation data.  Header validation ensures that files have the correct columns, names, and order before any data is processed.

Example of expected headers:

- Observation ID
- Ministry Contact
- Sampling Agency
- Project
- Work Order Number
- Location ID
- Field Visit Start Time
- Field Visit End Time
- Field Visit Participants
- Field Visit Comments
- Activity Comments
- Field Filtered
- Field Filtered Comment
- Field Preservative
- Field Device ID
- Field Device Type
- Sampling Context Tag
- Collection Method
- Medium
- Depth Upper
- Depth Lower
- Depth Unit
- Observed DateTime
- Observed Date Time End
- Observed Property ID
- Result Value
- Method Detection Limit
- Method Reporting Limit
- Result Unit
- Detection Condition
- Limit Type
- Fraction
- Data Classification
- Source of Rounded Value
- Rounded Value
- Rounding Specification
- Analyzing Agency
- Analysis Method
- Analyzed Date Time
- Result Status
- Result Grade
- Activity ID
- Activity Name
- Tissue Type
- Lab Arrival Temperature
- Specimen Name
- Lab Quality Flag
- Lab Arrival Date and Time
- Lab Prepared DateTime
- Lab Sample ID
- Lab Dilution Factor
- Lab Comment
- Lab Batch ID
- QC Type
- QC Source Activity Name
- Composite Stat
- Biological Life Stage

The service checks for missing, extra, or misordered headers and rejects files that do not conform.

## Key Responsibilities

- Header Validation: Checks that file headers match expected names and order, reporting errors for missing or extra headers.

- Row Validation: Validates each row for required fields, correct data types, and referential integrity against code tables (e.g., locations, projects, mediums, etc.).

- Local and API Validation: Performs local checks (e.g., ISO date formats, numeric fields) and calls external APIs to verify existence of referenced entities.

- Import Logic: Handles the creation and updating of visits, activities, specimens, and observations, ensuring that duplicates are managed and partial uploads are rolled back if necessary.

- Error Logging: Logs validation and import errors to the database and notifies users as needed.

- Activity Name Generation Logic: The system generates an “activity name” for each activity record using a specific set of rules, based on the data classification and available fields in the incoming row. This ensures that activity names are unique, descriptive, and consistent.

Activity Name Construction Rules:

- General Template:

```<User Supplied Activity Name>;<QC Type>;<Depth Upper>-<Depth Lower>m;<Medium>;<Location ID>;<Observed Datetime>```

# Special Cases:

- Only Depth Lower missing: Use only Depth Upper.
```<Activity Name>;<QC Type>;<Depth Upper>m;<Medium>;<Location ID>;<Observed Datetime>```
- Only Depth Upper missing: Use only Depth Lower.
```<Activity Name>;<QC Type>;<Depth Lower>m;<Medium>;<Location ID>;<Observed Datetime>```
- Both Depths missing: Omit depth.
```<Activity Name>;<QC Type>;<Medium>;<Location ID>;<Observed Datetime>```
- Activity Name and Depths missing: Omit both.
```<QC Type>;<Medium>;<Location ID>;<Observed Datetime>```
- All fields present: Use full template.
```<Activity Name>;<QC Type>;<Depth Upper>-<Depth Lower>m;<Medium>;<Location ID>;<Observed Datetime>```
- QC Type: If blank, defaults to “REGULAR”.

- Data Classification Adjustments: 
> - For `LAB` and `SURROGATE_RESULT`, certain fields are blanked out and QC Type is set to “REGULAR” if not provided.
> - For `FIELD_RESULT`, `ACTIVITY_RESULT`, `VERTICAL_PROFILE`, and `FIELD_SURVEY`, other fields are blanked or adjusted as per business rules.

For example, if a row has:

- Activity Name: "Sample A"
- QC Type: "REGULAR"
- Depth Upper: "5"
- Depth Lower: "10"
- Medium: "Water"
- Location ID: "LOC123"
- Observed Datetime: "2024-06-07T10:00:00Z"

The generated activity name would be:

```Sample A;REGULAR;5-10m;Water;LOC123;2024-06-07T10:00:00Z```

# Other Parsing Details

- Batch Processing: Files are processed in batches for efficiency, with batch size configurable via environment variables.

- Partial Upload Handling: If an error occurs during import, the system rolls back any partially imported data to maintain consistency.

- Error Reporting: All errors are logged and users are notified via the notifications service.

# Queuing

Queuing is managed by [fileSubmissionsService](https://github.com/bcgov/nr-enmods-dar/blob/main/backend/src/file_submissions/file_submissions.service.ts). When a file is uploaded, it is assigned a status of "QUEUED" and stored in the database.

The service provides methods to:

- Retrieve all queued files
- Retrieve files marked for rollback
- Retrieve files marked for deletion

Queued files are processed in order, and their status is updated as they move through validation and import steps.

# Deletions
Users with the EDT Delete or EDT Admin roles are authorized to perform delete operations on uploaded files. A "delete" refers specifically to the removal of data that was inserted into AQI via a submission file — it does not delete the file itself AND it does not delete records coming from other sources (other submission files or manual inserts into AQS). When an authorized user clicks the delete icon next to a file with the status “SUBMITTED,” that file is placed into a deletion queue with the status "DEL QUEUED". 

This queue is checked every five minutes. If any files are found in the queue, the deletion process begins. During this time, the submission queue is paused to prevent potential race conditions between data insertion and deletion. 

When a file is successfully submitted, EDT keep track of all the GUIDs that were created via this file during the submission process. So, a delete operation, will prompt EDT to search for these saved GUIDs. Once the GUIDs have been identified, EDT deletes the data in reverse hierarchical order — starting with Observations, followed by Specimens, Activities, and finally Field Visits. It is important to note that the deletion runs in a sequential order, i.e., it will delete all the observations one GUID at a time, then all specimens one GUID at a time, etc.

In simple terms, this approach ensures that child records are deleted before their parent records — effectively deleting from the bottom up in the data hierarchy. 

# Local Validation

Local validation is performed before any remote API calls. It checks:

- Required fields are present and not empty
- Date fields are valid ISO8601 and not in the future
- Numeric fields contain valid numbers
- Referential integrity against code tables (e.g., locations, projects, mediums, etc.)
- Business rules (e.g., only one visit per location per day, correct units, valid QC types, etc.)
- Errors are collected and reported back to the user. If any errors are found, the file is rejected and error logs are saved.

# Remote Dryrun Validation

After local validation, the system performs a remote dryrun validation by calling external AQI APIs.
This step simulates the import of observations without actually saving them, allowing the system to catch errors that only the remote service can detect (e.g., cross-entity validation, external referential integrity).

The results of the dryrun are merged with local validation errors. If any errors are found, the file is rejected and error logs are saved.

# References
See the `formulateActivityName` and `cleanRowBasedOnDataClassification` methods in `file_parse_and_validation.service.ts` for the exact implementation.

Business rules for activity name generation are encoded in these methods and are applied consistently across all file imports.