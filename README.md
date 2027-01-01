# terraform-aws-tenx-retriever-infra

Creates the AWS resources the Log10x Retriever needs: four SQS queues, the S3 buckets for logs and index, and the S3 event that starts indexing when a log file arrives.

To deploy the Retriever itself to EKS as well, use [`terraform-aws-tenx-retriever`](https://registry.terraform.io/modules/log-10x/tenx-retriever/aws), which includes this module.

## Usage

```hcl
module "tenx-retriever-infra" {
  source  = "log-10x/tenx-retriever-infra/aws"
  version = "0.9.3"

  tenx_retriever_index_queue_name    = "my-index-queue"
  tenx_retriever_query_queue_name    = "my-query-queue"
  tenx_retriever_subquery_queue_name = "my-subquery-queue"
  tenx_retriever_stream_queue_name   = "my-stream-queue"
}
```

```hcl
provider "aws" {
  region = "us-west-2"  # or your preferred region
}
```

The [examples](examples/) cover default settings, existing buckets and production.

## What it creates

- Four SQS queues: index, query, sub-query and stream, with long polling of 20 seconds by default
- S3 buckets for source files and index results, or the use of your existing ones
- An S3 event notification that sends each new matching file straight to the index queue
- A CloudWatch log group for query events (optional)
- CloudWatch metrics from that log group

Every resource carries your tags plus `terraform-module`, `terraform-module-version` and `managed-by`.

## Prerequisites

- **Terraform**: Version >= 1.0
- **AWS Provider**: Version >= 6.3.0
- **AWS Credentials**: Configured with appropriate permissions to create SQS queues and S3 buckets.

## Inputs

All four queues share the queue settings below.

| Name                                | Description                                                              | Type          | Default             | Required |
|-------------------------------------|--------------------------------------------------------------------------|---------------|---------------------|----------|
| `tenx_retriever_user_supplied_tags`  | Tags to apply to all generated resources                                | `map(string)` | `{}`                | No       |
| `tenx_retriever_index_queue_name`    | Name of the index SQS queue                                             | `string`      | `my-index-queue`    | No       |
| `tenx_retriever_query_queue_name`    | Name of the query SQS queue                                             | `string`      | `my-query-queue`    | No       |
| `tenx_retriever_subquery_queue_name` | Name of the sub-query SQS queue                                         | `string`      | `my-subquery-queue` | No       |
| `tenx_retriever_stream_queue_name`   | Name of the stream SQS queue                                            | `string`      | `my-stream-queue`   | No       |
| `tenx_retriever_queue_visibility_timeout`    | Visibility timeout for all queues in seconds                            | `number`      | `30`                | No       |
| `tenx_retriever_queue_message_retention`     | Number of seconds Amazon SQS retains a message for all queues           | `number`      | `345600` (4 days)   | No       |
| `tenx_retriever_queue_max_message_size`      | Maximum bytes a message can contain before rejection for all queues     | `number`      | `262144` (256 KB)   | No       |
| `tenx_retriever_queue_delay_seconds`         | Time in seconds that delivery of all messages will be delayed           | `number`      | `0`                 | No       |
| `tenx_retriever_queue_receive_wait_time`     | Time for which a ReceiveMessage call will wait (long polling) in seconds | `number`     | `20`                | No       |
| `tenx_retriever_create_index_source_bucket`  | Whether to create the S3 bucket for source files to be indexed          | `bool`        | `true`              | No       |
| `tenx_retriever_index_source_bucket_name`    | Name of the S3 bucket for source files to be indexed                    | `string`      | `my-tenx-index-bucket` | No    |
| `tenx_retriever_create_index_results_bucket` | Whether to create the S3 bucket for indexing results                    | `bool`        | `true`              | No       |
| `tenx_retriever_index_results_bucket_name`   | Name of the S3 bucket for indexing results                              | `string`      | `my-tenx-index-bucket` | No    |
| `tenx_retriever_index_results_path`          | Path within results bucket where indexing results will be stored        | `string`      | `indexing-results/` | No       |
| `tenx_retriever_index_trigger_prefix`        | S3 object key prefix filter for triggering indexing                     | `string`      | `app/`              | No       |
| `tenx_retriever_index_trigger_suffix`        | S3 object key suffix filter for triggering indexing                     | `string`      | `.log`              | No       |
| `tenx_retriever_query_log_group_name`        | Name of the CloudWatch Logs log group for query event logging. If empty, no log group is created and query event logging is disabled. | `string` | `""` | No |
| `tenx_retriever_query_log_group_retention`   | Number of days to retain query event logs in CloudWatch Logs            | `number`      | `7`                 | No       |
| `tenx_retriever_create_query_log_group`      | Whether the module creates the CloudWatch log group. Set `false` to use an existing log group managed outside this module (still requires `tenx_retriever_query_log_group_name`). | `bool` | `true` | No |
| `tenx_retriever_enable_observability_metrics` | Whether to create CloudWatch metric filters that extract operational metrics from the query log group. Requires `tenx_retriever_query_log_group_name`. | `bool` | `true` | No |
| `tenx_retriever_metric_namespace`            | CloudWatch namespace for retriever observability metrics                | `string`      | `Log10x/Retriever`  | No       |
| `tenx_retriever_metric_filter_name_prefix`   | Prefix for metric filter resource names. Empty (default) derives from the log group name (e.g. `/tenx/foo/query` → `tenx-foo-query`). | `string` | `""` | No |
| `tenx_retriever_metric_filter_dependencies`  | Optional list of resources the metric filters should wait for before being created. Required when `tenx_retriever_create_query_log_group = false` (BYO log group): pass the externally-managed log group resource so Terraform can sequence operations correctly. | `list(any)` | `[]` | No |

## Outputs

Set each variable in the last column from the matching output:

| Name                        | Description                                                      | Used For |
|-----------------------------|------------------------------------------------------------------|----------|
| `index_queue_url`           | Full URL of the index SQS queue                                  | `TENX_QUARKUS_INDEX_QUEUE_URL` |
| `query_queue_url`           | Full URL of the query SQS queue                                  | `TENX_QUARKUS_QUERY_QUEUE_URL` |
| `subquery_queue_url`        | Full URL of the sub-query SQS queue                              | `TENX_QUARKUS_SUBQUERY_QUEUE_URL` |
| `stream_queue_url`          | Full URL of the stream SQS queue                                 | `TENX_QUARKUS_STREAM_QUEUE_URL` |
| `index_source_bucket_name`  | Name of the S3 bucket for source files to be indexed            | Reference/Documentation |
| `index_results_bucket_name` | Name of the S3 bucket for indexing results                       | Reference/Documentation |
| `index_write_container`     | Full path for indexing results (bucket + path)                   | `tenx.quarkus.index.write.container` |
| `query_log_group_name`         | Name of the CloudWatch Logs log group for query events (empty if disabled). Always echoes the input variable. | `TENX_QUERY_LOG_GROUP` |
| `query_log_group_arn`          | ARN of the CloudWatch Logs log group for query events (empty if disabled). Constructed from name + region + account when the consumer brings their own log group. | IAM policy configuration |
| `observability_metric_namespace` | CloudWatch namespace where retriever observability metrics are published (empty when metrics are disabled) | Consumer-side alarm/dashboard wiring |
| `observability_metric_names`   | Map of canonical metric names (`stack_overflow`, `scan_complete`, `stream_worker_complete`, `stream_worker_skipped`, `results_writer_complete`, `launch_failed`, `bloom_blobs_scanned`, `bloom_blobs_matched`). Empty values when metrics are disabled. | Consumer-side alarm/dashboard wiring |

Set `tenx.quarkus.index.write.container` to the `index_write_container` output. If it is not set, results go to `{source-bucket}/tenx-index`.

## Example with custom settings

```hcl
module "tenx-retriever-infra" {
  source  = "log-10x/tenx-retriever-infra/aws"
  version = "0.9.3"

  # Queue Configuration
  tenx_retriever_index_queue_name    = "my-custom-index-queue"
  tenx_retriever_query_queue_name    = "my-custom-query-queue"
  tenx_retriever_subquery_queue_name = "my-custom-subquery-queue"
  tenx_retriever_stream_queue_name   = "my-custom-stream-queue"

  tenx_retriever_queue_visibility_timeout = 60
  tenx_retriever_queue_message_retention  = 604800  # 7 days
  tenx_retriever_queue_receive_wait_time  = 20      # Long polling (default)

  # S3 Indexing Configuration
  tenx_retriever_index_source_bucket_name   = "my-logs-bucket"
  tenx_retriever_index_results_bucket_name  = "my-index-results-bucket"
  tenx_retriever_index_results_path         = "processed/"
  tenx_retriever_index_trigger_prefix       = "logs/"
  tenx_retriever_index_trigger_suffix       = ".log"

  # CloudWatch Logs for query event logging (optional)
  tenx_retriever_query_log_group_name      = "/tenx/prod/retriever/query"
  tenx_retriever_query_log_group_retention = 30

  tenx_retriever_user_supplied_tags = {
    Environment = "Production"
    Project     = "DataStreaming"
  }
}
```

## How indexing starts

Upload a file that matches the trigger prefix and suffix (`app/` and `.log` by default), and S3 queues it for indexing. Results go to the results bucket under `tenx_retriever_index_results_path`.

### Bucket Configuration Options

- **Same bucket for source and results**: Set both bucket names to the same value (default behavior)
- **Separate buckets**: Provide different names for source and results buckets
- **Use existing buckets**: Set `tenx_retriever_create_index_source_bucket` or `tenx_retriever_create_index_results_bucket` to `false`

### Log Group Configuration Options

- **Module-managed (default)**: Set `tenx_retriever_query_log_group_name`. The module creates the log group with the configured retention.
- **Bring your own**: Also set `tenx_retriever_create_query_log_group = false`. The log group must already exist.
- **Disabled**: Leave `tenx_retriever_query_log_group_name` empty. Query event logging and the metrics are then off.

Each query writes its progress, diagnostics and errors to log streams named `{queryID}/{workerID}`.

### Observability Metrics

With a query log group set, the module publishes eight CloudWatch metrics in the `Log10x/Retriever` namespace. Turn them off with `tenx_retriever_enable_observability_metrics = false`.

| Metric | Source log line | Use |
|---|---|---|
| `ScanCompleteCount` | `scan complete:` | Per-query throughput |
| `StreamWorkerCompleteCount` | `stream worker complete:` | Successful stream-worker completions |
| `StreamWorkerSkippedCount` | `stream worker skipped:` | Workers that exceeded `processingTimeLimit`: alarm on a sustained surge |
| `ResultsWriterCompleteCount` | `results writer complete:` | Result-write throughput |
| `LaunchFailedCount` | `could not launch pipeline` | Pipeline configuration or override mismatch: alarm on any value above 0 |
| `BloomBlobsScanned` | `scan complete:` (JSON `$.fields.scanned`) | Denominator of the bloom hit rate |
| `BloomBlobsMatched` | `scan complete:` (JSON `$.fields.matched`) | Bloom hit rate, as `(matched / scanned) * 100` |
| `StackOverflowCount` | `StackOverflowError` | Alarm on any value above 0 |

Build your own alarms and dashboards from the module outputs:

```hcl
resource "aws_cloudwatch_metric_alarm" "stack_overflow" {
  alarm_name          = "retriever-stack-overflow"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 1
  threshold           = 0
  period              = 60
  statistic           = "Sum"
  metric_name         = module.tenx_retriever_infra.observability_metric_names.stack_overflow
  namespace           = module.tenx_retriever_infra.observability_metric_namespace
  treat_missing_data  = "notBreaching"
  alarm_actions       = [var.oncall_sns_topic_arn]
}
```

Metric filter names come from the log group name: `/tenx/prod/retriever/query` gives `tenx-prod-retriever-query-stack-overflow`. Set `tenx_retriever_metric_filter_name_prefix` to keep the names the same across module upgrades.

#### Ordering with a bring-your-own log group

Pass the log group resource in `tenx_retriever_metric_filter_dependencies`, so Terraform creates it before the metric filters. Otherwise the first `terraform apply` can fail with `ResourceNotFoundException`.

```hcl
resource "aws_cloudwatch_log_group" "retriever_query" {
  name              = "/tenx/prod/retriever/query"
  retention_in_days = 14
}

module "tenx_retriever_infra" {
  source  = "log-10x/tenx-retriever-infra/aws"
  version = "0.9.3"

  # ... other config ...

  tenx_retriever_query_log_group_name        = aws_cloudwatch_log_group.retriever_query.name
  tenx_retriever_create_query_log_group      = false
  tenx_retriever_metric_filter_dependencies  = [aws_cloudwatch_log_group.retriever_query]
}
```

See also the module on the [Terraform Registry](https://registry.terraform.io/modules/log-10x/tenx-retriever-infra/aws).

## License

This repository is licensed under the [MIT License](LICENSE).

The Log10x engine is free on up to 10 nodes with no licence token, and priced per node above that. See [pricing](https://www.log10x.com/pricing).
