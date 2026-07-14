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

The beginFileValidation method is a scheduled cron job that runs every minute. Its primary responsibility is to manage the lifecycle of file processing, including validation, rollback, deletion, and triggering data refreshes from the AQS system. It ensures that files are processed in a controlled, safe, and consistent manner, respecting system maintenance windows and external service health.

## Workflow Steps

### 1. Maintenance Window Check
- If a maintenance window is active, file processing is skipped and a warning is logged.

### 2. Acquire File Processing Lock
- Attempts to acquire a lock for file processing to prevent concurrent operations.
- If the lock cannot be acquired, the function exits.

### 3. AQS Health Check
- Performs a health check on the AQS service before processing files.
- If AQS is unavailable, releases the lock and exits.

### 4. Top-of-the-Hour Data Pull Down
- Checks if the current system time is at the top of the hour (minute == 0).
- If true, triggers a data refresh from AQS by calling `fetchAQSSData`.

### 5. Rollback Check
- Checks for files that need to be rolled back (e.g., due to partial or failed imports).
- If rollback files are found, processes them and logs the outcome.
- If no rollback files, continues to deletion check.

### 6. Deletion Check
- Checks for files queued for deletion. These files have the status of `DEL QUEUED` in the database.
- If deletion files are found, processes them and logs the outcome.
- If no deletion files, continues to file validation.

### 7. File Validation Queue
- Checks for files queued for validation. These files have status of `QUEUED` in the database.
- If no files are found, logs that there are no files to process, releases the lock, and exits.
- If files are found, processes them one at a time using `processFiles`.

## Key Features
- **Locking:** Ensures only one file processing operation runs at a time.
- **Health Checks:** Prevents file processing if AQS is down.
- **Maintenance Window:** Skips file processing during scheduled maintenance.
- **Batch Operations:** Handles rollbacks and deletions before new file processing.
- **Data Refresh:** Automatically refreshes code tables and reference data from AQS at the top of every hour.
- **Logging:** Provides detailed logs for each step and decision point.

## Error Handling
- If any step fails (e.g., AQS is down, lock cannot be acquired), the job logs the error and exits gracefully.
- All operations are wrapped in try/catch blocks to ensure errors do not crash the cron job.

# Imported Data
It should be noted that the when the observation data has been inserted, the extended attribute of `Upload File Name` is not the same as the file name the user uploads. The only difference here is that at the end of the file name, there is a GUID that is appended. For example, if the filename is `myUploadFile.csv` then the extended attribute for the Upload File Name would be `myUploadFile-131a1db0-31fd-4aed-95ba-fc63e809dcfa.csv`.

Having the GUID appended to the name helps the importer know what data needs to be deleted if a delete has been requested. For example, if the user uploads two files with the same name but different data and they wish to delete data related to only one file, then, not having the GUID would delete the data related to both the files. However, because that GUID is unique to each file submission, adding that to the filename would ensure the data being deleted is related to that file only.

Once the data is in AQS, a user can search for observations against this extended attribute (Upload File Name). They can search via the original file name, i.e., `myUploadFile`. This will result in retrieving ALL observations that have `myUploadFile` in the Upload File Name. What this means is that if two files were uploaded with the same name then all observations for both of those files will be returned. However, if the user wants to find the correct GUID for the file they want to search for, they will have to manually follow the data hierarchy and compare it to the original file upload. Once they have found the correct one on AQS, they can copy the value in the Upload File Name extended attribute and use that for their search.

# Deletions
Users with the EDT Delete or EDT Admin roles are authorized to perform delete operations on uploaded files. A "delete" refers specifically to the removal of data that was inserted into AQS via a submission file — it does not delete the file itself AND it does not delete records coming from other sources (other submission files or manual inserts into AQS). When an authorized user clicks the delete icon next to a file with the status “SUBMITTED,” that file is placed into a deletion queue with the status "DEL QUEUED". 

This queue is checked as part of `beginFileValidation`. If any files are found in the queue, the deletion process begins. During this time, the submission queue is paused to prevent potential race conditions between data insertion and deletion. 

When a file is successfully submitted, EDT keep track of all the GUIDs that were created via this file during the submission process. So, a delete operation, will prompt EDT to search for these saved GUIDs. Once the GUIDs have been identified, EDT deletes the data in reverse hierarchical order — starting with Observations, followed by Specimens, Activities, and finally Field Visits. It is important to note that the deletion runs in a sequential order, i.e., it will delete all the observations one GUID at a time, then all specimens one GUID at a time, etc.

In simple terms, this approach ensures that child records are deleted before their parent records — effectively deleting from the bottom up in the data hierarchy. 

# Validation Rules Documentation

This document outlines all the validation rules and data cleaning logic implemented in `file_parse_and_validation.service.ts` for the file import and processing routines. It includes both field-level validation and data cleaning based on data classification.

CSV and Excel files are accepted regardless of file extension capitalization. 
- Unsupported file types are rejected with the message: 'Invalid file type {filename}. Only .xlsx and .csv files are acceptable.'
- Corrupted file will be rejected with error message: ' {fileNameFromUser}  is an unrecognized format or is corrupted. If this your first time seeing this error re-save your file as .csv or .xlsx and try again.'


When CSV or XLSX file is upload with additional columns it would be rejected with error message: 
ERROR: Row 1: Header - Invalid number of headers. Missing, misplaced, and extra headers detected. See details below:
Missing headers: ...
Misplaced headers: ...
Extra headers: ...


---

## 1. Field-Level Validation Rules

### 1.1. Date and Time Fields
- **Fields:** `FieldVisitStartTime`, `FieldVisitEndTime`, `ObservedDateTime`, `ObservedDateTimeEnd`, `AnalyzedDateTime`, `LabArrivalDateandTime`, `LabPreparedDateTime`
- **Rules:**
  - Must be valid ISO 8601 date-time strings.
  - Must include a timezone offset (`+hh:mm` or `-hh:mm`).
  - Year must not be greater than the current year.
  - `FieldVisitStartTime` must not be after `FieldVisitEndTime`.
  - `ObservedDateTime` must not be after `ObservedDateTimeEnd`.
  - For `FIELD_RESULT` or `VERTICAL_PROFILE`, `FieldVisitStartTime` must equal `ObservedDateTime`.

### 1.2. Numerical Fields
- **Fields:** `DepthUpper`, `DepthLower`, `ResultValue`, `MethodDetectionLimit`, `MethodReportingLimit`, `LabArrivalTemperature`
- **Rules:**
  - Must be valid numbers (integer or float).
  - Result values are not ALWAYS numerical, they can be categorical (values are TEXT). This is because some Observed Properties require categorical result values.
  - Result values can also be blank. 

### 1.3. Unit Fields
- **Fields:** `ResultUnit`, `Depth Unit`
- **Rules:**
  - Must be present and valid if required by the context.

### 1.4. Lookup/Reference Fields
- **Fields:** `SamplingAgency`, `Project`, `LocationID`, `FieldPreservative`, `CollectionMethod`, `Medium`, `DetectionCondition`, `Fraction`, `ResultStatus`, `ResultGrade`, `TissueType`, `QCType`, `SpecimenName`, `AnalyzingAgency`, `AnalysisMethod`
- **Rules:**
  - Must exist in the corresponding code/lookup tables (validated via API/database lookup).
  - If not found, an error is logged.

### 1.5. Conditional/Contextual Rules
- **CompositeStat:**
  - If present, must be valid for the given `DataClassification`.
- **FieldFiltered:**
  - Optional for `LAB` or `SURROGATE_RESULT`, otherwise must be blank.
- **TissueType:**
  - Optional for `LAB` or `SURROGATE_RESULT`.
- **SourceOfRoundedValue, RoundedValue, RoundingSpecification:**
  - If `SourceOfRoundedValue` is provided, `RoundedValue` and `RoundingSpecification` must be consistent with its value.
- **QCType, TissueType, SpecimenName:**
  - For `LAB` or `SURROGATE_RESULT`, must be present and valid.

### 1.6. Visit and Activity Uniqueness
- Only one visit per location per day is allowed.
- Visit/activity existence is checked via API calls; duplicates or missing records are flagged.

### 1.7. Detection Condition
- Allow Result Value and Result Unit to be null when detection condition is `PRESENT` and if medium is Animal -  * OR Plant - * 
- Do not allow detection condition `PRESENT` if medium is NOT Animal - * or Plant - *
---

## 2. Data Cleaning Based on Data Classification

The function `cleanRowBasedOnDataClassification(rowData)` applies the following logic:

### 2.1. General Cleaning
- Converts the following fields to uppercase and/or replaces spaces with underscores:
  - `QCType`, `DataClassification`, `DetectionCondition`, `FieldPreservative`
- `Fraction` is converted to uppercase.
- `ActivityName` is reformulated using a custom logic based on several fields.

### 2.2. For `LAB` or `SURROGATE_RESULT`
- Set the following fields to blank or default values:
  - `ObservationID`, `FieldDeviceID`, `FieldDeviceType`, `SamplingContextTag`, `LimitType`, `ActivityID` = ""
  - `ResultStatus` = "Preliminary"
  - `ResultGrade` = "Ungraded"
  - `ActivityName` = reformulated value
  - `TissueType` = `rowData.TissueType` if `Medium` is "Animal - Fish", else blank

### 2.3. For `FIELD_RESULT`, `ACTIVITY_RESULT`, `VERTICAL_PROFILE`, `FIELD_SURVEY`
- Set the following fields to blank or default values:
  - `ObservationID`, `SamplingContextTag`, `LimitType`, `ActivityID` = ""
  - `ResultStatus` = "Preliminary"
  - `ResultGrade` = "Ungraded"
  - `ActivityName` =
    - For `ACTIVITY_RESULT`: reformulated value
    - For `FIELD_SURVEY`: reformulated value + ";FS"
    - Otherwise: blank
  - `FieldFiltered`, `FieldFilteredComment`, `FieldPreservative`, `Fraction`, `LabArrivalTemperature`, `LabQualityFlag`, `LabArrivalDateandTime`, `LabPreparedDateTime`, `LabSampleID`, `LabDilutionFactor`, `QCSourceActivityName`, `AnalyzingAgency`, `AnalysisMethod`, `AnalyzedDateTime`, `QCType`, `CompositeStat`, `TissueType` = ""
  - `SpecimenName` = `rowData.SpecimenName` if `FIELD_SURVEY`, else blank
  - `BioLifeStage` = `rowData.BioLifeStage` if `FIELD_SURVEY`, else blank

---

## 3. Error Handling
- For each validation failure, an error log is created with the row number, error type, and a descriptive message.
- If a runtime error occurs during validation, a generic error message is logged for the affected field.

---

## 4. Additional Notes
- All validations are performed per row during file import.
- Some validations involve API/database lookups for reference data.
- Data cleaning ensures that only relevant fields are populated based on the data classification, and all others are set to blank or default values as required by business rules.

# References
See the `formulateActivityName` and `cleanRowBasedOnDataClassification` methods in `file_parse_and_validation.service.ts` for the exact implementation.

Business rules for activity name generation are encoded in these methods and are applied consistently across all file imports.