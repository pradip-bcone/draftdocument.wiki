# Overview

As a Provider Data Scientist,the ability to add File Validation as a part of the Data Pipeline to configure various kind of File Validation checks.

Adding File Validation step as a part of the Data Pipeline helps the Provider Data Scientist to :

* Data Scientist configures whether the job should fail/stops if the validation fails
* Data Scientist configures the various validation Rules that needs to be checked as part of Validation i. Empty File Check ii.Unnamed Column Headers iii. Duplicate Column Check Post Pipeline execution, an audit message about the status of File Validation and information about success/failure of the specific Data Pipeline is logged


# Assumptions:

File to be validated(Input file) must be in .CSV format

# File Validation Architecture:

![File Validation Architecture](https://github.com/BconeLabs/Documentation/blob/dev/images/NeoReleaseJul19/Pipeline/FVblockflow1.png)


| LAMBDA                               | DESCRIPTION                                                             | REQUEST OBJECT             | RESPONSE OBJECT            | TEST COLUMN 1 | TEST COLUMN 2 | TEST COLUMN 3 |
|--------------------------------------|-------------------------------------------------------------------------|----------------------------|----------------------------|---------------|---------------|---------------|
| [SYS_PIPELINE_VALIDATION](https://www.bcone.com/events/) {:target="_blank"}              | This Lambda is used to trigger dictionary/file validation glue job      | Step function state object | Step function state object | Testing 1     | Testing 2     | Testing 3     |
| SYS_CHECK_PIPELINE_VALIDATION_STATUS | This Lambda is used to check dictionary/file validation glue job status | Step function state object | Step function state object | Testing 1     | Testing 1     | Testing 1     |
| TEST ROW 1                           | TEST ROW 2                                                              | TEST ROW 3                 | TEST ROW 4                 | TEST ROW 5    | TEST ROW 6    |               |