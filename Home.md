# Local Validation
This section will go over some of the local validation rules that the import puts the file through when it is uploaded.

The importer parses the upload file and reads it row by row. For each row, the importer will do some simple validation checks for most of the fields, for example, ensure that the format for dates and numerical columns are correct, it will also check if mandatory fields have been entered. In addition to this, the importer will do some database look ups to ensure that the value entered is a valid value in AQS. The following columns are validated via a database look up:

1. Observed property Id
2. 