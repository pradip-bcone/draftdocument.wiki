# Data Quality Assessment

A Data Quality Assessment (DQA) is a distinct phase within the data quality life-cycle that is used to verify the source, quantity and impact of any data items that breach pre-defined data quality rules. Data quality assessment exposes issues with technical and business data that allow the organization to properly plan for data cleansing and enrichment strategies. This is usually done to maintain the integrity of systems, quality assurance standards and compliance concerns. Generally, technical quality issues such as inconsistent structure and standard issues, missing data or missing default data, and errors in the data fields are easy to spot and correct.

Steps to execute DQA on the Bristlecone NEO® are:

1. These steps are configured as Apache Spark jobs in the 'NeoDev_EMR_STEP_CONFIG_MASTER' table in DynamoDB. The user can also configure custom jobs in the same table. Once the jobs are configured, these can be executed for different files using the configuration in 'NeoDev_NEO_FILE_CONFIG' table in DynamoDB.

1. Next, configure the Bristlecone NEO® data pipeline for that file type (.csv) using File_Config_Name which is stored in table 'NeoDev_NEO_FILE_CONFIG' in DynamoDb. The file when it is ingested into the platform (AWS S3 bucket) is picked up by the AWS Lambda function using this File Name as configured in this step.

1. Configure the Data Dictionary for the foreordained file. This is elaborated in the Data Dictionary validation section.

1. Configure the Data Transformations for the file. This is elaborated in the [Data Trasformation](https://www.bcone.com/blog/) section.

1. After the above configurations execute the Data Pipeline by dropping the file into the configured S3 bucket.


