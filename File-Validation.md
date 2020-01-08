# Overview

As a Provider Data Scientist,the ability to add File Validation as a part of the Data Pipeline to configure various kind of File Validation checks.

Adding File Validation step as a part of the Data Pipeline helps the Provider Data Scientist to :

* Data Scientist configures whether the job should fail/stops if the validation fails
* Data Scientist configures the various validation Rules that needs to be checked as part of Validation i. Empty File Check ii.Unnamed Column Headers iii. Duplicate Column Check Post Pipeline execution, an audit message about the status of File Validation and information about success/failure of the specific Data Pipeline is logged


# Assumptions:

File to be validated(Input file) must be in .CSV format

# File Validation Architecture:

![File Validation Architecture]((https://github.com/BconeLabs/Documentation/blob/dev/images/NeoReleaseJul19/Pipeline/FVblockflow1.png))