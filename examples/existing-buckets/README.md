# Existing buckets example

Adds Log10x Retriever indexing to S3 buckets you already have.

The module uses your existing buckets and configures an event notification on the source bucket. Applying this replaces any event notifications already on the source bucket. Bucket policies stay as they are.

## What this creates

- Four SQS queues, with permission for S3 to send messages to the index queue
- An S3 event notification on `my-existing-logs-bucket` for files matching `data/*.log`
- A CloudWatch log group for query events: `/tenx/my-retriever/query`

Index results go to `s3://my-existing-results-bucket/tenx-indexing/`.

## Prerequisites

- The buckets `my-existing-logs-bucket` and `my-existing-results-bucket` exist.
- You can configure S3 bucket notifications and create IAM policies for S3 to SQS messaging.

## Usage

```bash
terraform init
terraform plan
terraform apply
```

## Test indexing

```bash
aws s3 cp test.log s3://my-existing-logs-bucket/data/test.log
```

The Retriever indexes the file.
