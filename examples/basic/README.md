# Basic example

Deploys the Log10x Retriever infrastructure with default settings.

## What this creates

- Four SQS queues: `my-index-queue`, `my-query-queue`, `my-subquery-queue` and `my-stream-queue`
- One S3 bucket for source files and index results: `my-tenx-index-bucket`
- An S3 event notification that starts indexing for `.log` files under `app/`
- A CloudWatch log group for query events: `/tenx/my-retriever/query`

## Usage

```bash
terraform init
terraform plan
terraform apply
```

## Connect the Retriever

```bash
export TENX_QUARKUS_INDEX_QUEUE_URL=$(terraform output -raw index_queue_url)
export TENX_QUARKUS_QUERY_QUEUE_URL=$(terraform output -raw query_queue_url)
export TENX_QUARKUS_SUBQUERY_QUEUE_URL=$(terraform output -raw subquery_queue_url)
export TENX_QUARKUS_STREAM_QUEUE_URL=$(terraform output -raw stream_queue_url)
export TENX_QUARKUS_INDEX_WRITE_CONTAINER=$(terraform output -raw index_write_container)
```

## Test indexing

```bash
aws s3 cp myfile.log s3://my-tenx-index-bucket/app/myfile.log
```

The Retriever indexes the file.
