# Production example

Separate buckets, 14-day message retention and your own names and tags.

## What this creates

- Four SQS queues: `prod-tenx-index-queue`, `prod-tenx-query-queue`, `prod-tenx-subquery-queue` and `prod-tenx-stream-queue`
- An S3 bucket for source files: `prod-logs-bucket`
- An S3 bucket for index results: `prod-index-results-bucket`
- An S3 event notification that starts indexing for `.json` files under `logs/`
- A CloudWatch log group for query events: `/tenx/prod/retriever/query`

## Usage

```bash
terraform init
terraform plan
terraform apply
```

## Connect the Retriever

```bash
export TENX_QUARKUS_INDEX_QUEUE_URL=$(terraform output -json queue_urls | jq -r '.index')
export TENX_QUARKUS_QUERY_QUEUE_URL=$(terraform output -json queue_urls | jq -r '.query')
export TENX_QUARKUS_SUBQUERY_QUEUE_URL=$(terraform output -json queue_urls | jq -r '.subquery')
export TENX_QUARKUS_STREAM_QUEUE_URL=$(terraform output -json queue_urls | jq -r '.stream')
export TENX_QUARKUS_INDEX_WRITE_CONTAINER=$(terraform output -raw index_write_container)
```

## Test indexing

```bash
aws s3 cp data.json s3://prod-logs-bucket/logs/data.json
```

The Retriever indexes the file and writes the results to `s3://prod-index-results-bucket/indexed/`.
