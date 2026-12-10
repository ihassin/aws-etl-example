# Intro

AWS Glue exampple creating a database, crawler, etl job, Athena queries

The ETL workflow ingests `data/CityData.csv` which lists some cities with missing values for 'state'.
It then runs a data quality script that flags that the values are missing and the ETL workflow will call another script to correct the data replacing the missing values with 'n/a' using Python code in `scripts`.

The results can be monitored using an `Athena` query or using `duckdb` to check the resulting Parquet files. (See below)

# Setup

## Environment setup

Create a `.env` file using `env.example` structure using the values of your choice.

## AWS Profile and credentials

Your rc file, i.e. .zshrc, should contain an exported environment variable named `AWS_GLUE_EXAMPLE_PROFILE`. This variable's value is the AWS profile name used to run the code.

For example:
```shell
export AWS_GLUE_EXAMPLE_PROFILE=AWS_GLUE_EXAMPLE_PROFILE
```

In conjunction with this, create the '[AWS_GLUE_EXAMPLE_PROFILE]' entry in your local credentials file, i.e. `~/.aws/credentials`.
For example:
```shell
[AWS_GLUE_EXAMPLE_PROFILE]
aws_access_key_id=ABC
aws_secret_access_key=DEF
aws_session_token=GHI
```

## AWS Region

Your rc file, i.e. .zshrc, should contain an exported environment variable named `AWS_GLUE_EXAMPLE_REGION`. This variable's value is the AWS region name used to run the code.

For example:
```shell
export AWS_GLUE_EXAMPLE_REGION=us-east-1
```

## S3 Bucket name

Your rc file, i.e. .zshrc, should contain an exported environment variable named `STAGING_BUCKET_NAME`. This variable's value is the name of the bucket that code and data will be using.

For example:
```shell
export STAGING_BUCKET_NAME=com-yourcompany-bucket-name
```

# Running stuff

run `./workflow-create.sh` to create the workflow that will run when triggered.

run `./workflow-feed.sh` that loads data to the `STAGING_BUCKET_NAME` S3 bucket, triggering the workflow.
Please note that the job won't run unless it's the first time, or if the data is identical to a previous run. This is by design

run `./workflow-delete.sh` to remove everything.

# Monitoring

Monitor the workflow [here](https://us-east-1.console.aws.amazon.com/glue/home?region=us-east-1#/v2/etl-configuration/workflows/view/CityDataWorkflow?activeViewTab=id-tab-history)

Monitor the workflow logs [here](https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#logsV2:log-groups/log-group/$252Faws$252Flambda$252Fstart-glue-workflow)

Monitor the crawler [here](https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#logsV2:log-groups/log-group/$252Faws-glue$252Fcrawlers/log-events/CityDataCrawler)

Monitor jobs [here](https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#logsV2:log-groups/log-group/$252Faws-glue$252Fjobs$252Foutput)

Monitor errors [here](https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#logsV2:log-groups/log-group/$252Faws-glue$252Fjobs$252Ferror)

# Verifying the work manually

## Parquet files

- Install duckdb using `brew install duckdb`
- Download the parquet file from the curated folder in S3
- Run the query: `duckdb -c "SELECT * FROM '~/Downloads/file.snappy.parquet';"`

## Using Athena

- Run the Athena queries in 'Saved Queries' using the console
- Run `./athena_query.rb` (after installing ruby and running `bundle`)

# Technotes

## Crawler

Creating a table for the Crawler is not needed as the crawler will create one on its first run.

## ENV parameters

Most are self-explanatory.
The two below 
```shell
PROCESSED_QUERY_ID=AthenaProcessedCityDataQueryId
RAW_QUERY_ID=AthenaOriginalCityDataQueryId

```
are from CloudFormation output:
```yaml
  AthenaProcessedCityDataQueryId
    Value: !Ref ProcessedCityDataAthenaNamedQuery
    Description: Returns the data after transformation

  AthenaOriginalCityDataQueryId:
    Value: !Ref CityDataAthenaNamedQuery
    Description: Returns the data prior to transformation

```
And are used by the `athena_query.rb` script to get to Athena's query IDs based on the CF query object names.
