---
tags:
  - aws/dva-c03
  - aws/service
  - flashcard
domain: "Domain 1: Development with AWS Services"
status: 🔴 Learning
last_reviewed: 2026-12-06
---
# ☁️ DynamoDB Streams

## 📖 Service Overview

**Amazon DynamoDB Streams** is a change data capture (CDC) capability built into [[Amazon-DynamoDB]]. When enabled on a table, it records a time-ordered sequence of item-level data changes. Applications can consume these records in near-real time to react to inserts, updates, and deletes without repeatedly scanning or querying the source table.

A stream record represents a change to one item. It includes the item's primary key and metadata about the modification. Depending on the configured **StreamViewType**, the record can also contain the complete item before the change, after the change, or both.

Typical use cases:

- **Event-driven processing:** Trigger an AWS Lambda function when an order, payment, account, or inventory item changes.
- **Data synchronization:** Propagate changes from a DynamoDB table to another data store or search index.
- **Audit and change tracking:** Inspect old and new item images to determine what changed.
- **Notifications and workflows:** Start downstream business processes after an item is inserted, modified, or deleted.
- **TTL deletion processing:** Detect items deleted by DynamoDB Time to Live (TTL), then archive or process them before stream retention expires.
- **Analytics and integration:** Feed item-level changes to a custom consumer or an event-routing pipeline.

### How it works

1. An application writes an item to a DynamoDB table using operations such as `PutItem`, `UpdateItem`, or `DeleteItem`.
2. If DynamoDB Streams is enabled, DynamoDB creates a stream record for the item-level change.
3. Records are organized into **shards**. Each record has a sequence number.
4. A consumer reads the records. The common serverless pattern is an AWS Lambda **event source mapping**, which polls the stream and invokes the function with batches of records.
5. The consumer processes the change and can write to other AWS services or trigger another workflow.

```mermaid
graph LR
    A[Application / API] -->|PutItem, UpdateItem, DeleteItem| B[(DynamoDB Table)]
    B -->|Item-level change| C[ DynamoDB Stream ]
    C -->|Records organized in shards| D[Lambda Event Source Mapping]
    D -->|Batch of stream records| E[AWS Lambda Function]
    E --> F[(Downstream DynamoDB / RDS)]
    E --> G[Amazon S3 / OpenSearch]
    E --> H[Amazon SNS / SQS]
    C -.->|Alternative consumer| I[Custom SDK / Kinesis Adapter]
```

> [!abstract] Feynman Elevator Pitch
> **One-Sentence Summary**: DynamoDB Streams is a short-lived change log that records what happened to each DynamoDB item so other applications can react to those changes.
> **Analogy**: Imagine a shop's inventory book with a carbon copy for every item change. Whenever stock is added, changed, or removed, a copy of that change is placed in a chronological tray for other departments to collect and process.

### Stream view types

| `StreamViewType` | What the stream record contains | Choose it when |
|---|---|---|
| `KEYS_ONLY` | Only the modified item's key attributes | The consumer only needs to identify which item changed |
| `NEW_IMAGE` | The complete item after the modification | The consumer needs the latest item state |
| `OLD_IMAGE` | The complete item before the modification | The consumer needs the previous item state |
| `NEW_AND_OLD_IMAGES` | Both the old and new item images | The consumer must compare before-and-after values, such as tracking a price or status change |

**Important:** `StreamViewType` cannot be edited in place after the stream is configured. To change it, disable the existing stream and enable a new one. Re-enabling creates a stream with a new stream descriptor/ARN. [AWS: Enabling a stream](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.html)

### Record event names

| `eventName` | Meaning |
|---|---|
| `INSERT` | A new item was added |
| `MODIFY` | An existing item was changed |
| `REMOVE` | An item was deleted |

A `PutItem` or `UpdateItem` operation that does not actually change the item does **not** produce a stream record. [AWS: Stream record structure](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_streams_Record.html)

---

## ⚡ 1. The 80/20 Core Mechanics

> [!danger] Hard Limits (Exam Eliminators)
> - **Stream retention:** **24 hours**. Records older than 24 hours are trimmed automatically; Streams is not a long-term event archive. There is no setting to extend DynamoDB Streams retention.
> - **`GetRecords` response:** Maximum **1 MB of data OR 1,000 records**, whichever limit is reached first, per API call.
> - **Shard iterator lifetime:** **15 minutes** after it is returned by `GetShardIterator`. An expired iterator must be replaced with a new one.
> - **Lambda batch size:** Default **100** records; maximum **10,000** records for a DynamoDB Streams event source mapping. The actual batch is also constrained by the **6 MB Lambda invocation payload limit**.
> - **Lambda batching window:** Default **0 seconds**; maximum **300 seconds (5 minutes)**.
> - **Lambda parallelization factor:** Default **1**; configurable from **1 to 10** concurrent batches per shard. Per-item ordering is preserved.
> - **Simultaneous readers:** Design for no more than **2 processes reading the same shard at once**. More readers can cause throttling. For global tables, AWS recommends limiting this to **1 Lambda function per shard** to avoid throttling.
> - **Lambda polling cadence:** Lambda polls each shard at a base rate of **4 times per second**.
> - **Important boundary:** These limits describe different layers. The 1 MB / 1,000-record limit is for the low-level Streams `GetRecords` API; the 10,000-record batch size and 6 MB payload cap apply to Lambda event source mappings.
>
> Sources: [DynamoDB Streams](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.html), [GetRecords API](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_streams_GetRecords.html), [Lambda with DynamoDB](https://docs.aws.amazon.com/lambda/latest/dg/with-ddb.html), [Lambda event source parameters](https://docs.aws.amazon.com/lambda/latest/dg/services-ddb-params.html).

### Operational Model

- **Pricing:** Enabling a stream does not incur a charge merely because it is idle. `GetRecords` reads by non-Lambda consumers are billed as DynamoDB Streams read requests. Lambda-based stream reads are free of DynamoDB Streams read-request charges, but normal Lambda invocation and other downstream service charges still apply. The first **2.5 million non-Lambda stream read requests per month per account per Region** are free, according to the current Streams cost guidance. [AWS: Evaluate your Streams usage](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/CostOptimization_StreamsUsage.html)
- **Invocation / Access Patterns:** DynamoDB Streams is a pull-based change log. With Lambda, the event source mapping polls the stream and invokes the function; the table does not directly push an invocation to Lambda. A custom consumer uses the Streams API (`DescribeStream`, `GetShardIterator`, `GetRecords`) or a compatible adapter.
- **State Behavior:** The stream is a temporary record of item changes, not the table's current-state database and not a permanent event store. Consumers should persist any data they need beyond the 24-hour retention period.
- **Change capture:** Records are created for item-level inserts, modifications, and deletes. A stream record includes the primary key; images depend on `StreamViewType`.
- **Ordering:** DynamoDB Streams preserves modification order for an individual item (its full primary key). It does **not** promise a single global order across every item or across the whole table.
- **Exactly-once distinction:** AWS documents that each stream record appears exactly once in the stream. However, Lambda event source mappings provide **at-least-once processing**, so a function can receive a record more than once. Make the consumer **idempotent** (for example, use an event ID or business idempotency key to prevent duplicate side effects).
- **Shard lifecycle:** Shards are managed by DynamoDB and can be created, closed, split, or replaced as table partitions evolve. Consumers must handle shard changes. A parent shard must be processed before its child shard to preserve shard-lineage ordering. Lambda handles shard discovery and lineage for you.
- **Starting position with Lambda:** `TRIM_HORIZON` starts from the oldest records still available; `LATEST` starts near the newest records. Because event-source-mapping creation or updates are eventually consistent and can take several minutes to begin polling, `LATEST` can miss records during that transition. Use `TRIM_HORIZON` when avoiding missed records is more important than replaying older retained records.
- **Changing the stream:** Disable and re-enable the stream to change its view type. This creates a new stream ARN. Update consumers to use the latest stream ARN returned by `DescribeTable` (`LatestStreamArn`).

### Low-level Streams API flow

1. `ListStreams` — Find stream descriptors for a table or account/Region.
2. `DescribeStream` — Get stream details and shard metadata.
3. `GetShardIterator` — Obtain a cursor for a position in a shard.
4. `GetRecords` — Read records from that shard using the iterator; continue with `NextShardIterator`.

Common `GetShardIterator` starting positions include `TRIM_HORIZON`, `LATEST`, `AT_SEQUENCE_NUMBER`, and `AFTER_SEQUENCE_NUMBER`. The Lambda event source mapping's `StartingPosition` supports `TRIM_HORIZON` and `LATEST`.

---

## 🔗 2. Integrations & Security

- **Upstream Producers:** Any application or AWS service that creates, updates, or deletes items in the DynamoDB table. TTL expiry can also result in a `REMOVE` record.
- **Primary Downstream Consumer:** **AWS Lambda** using an event source mapping. This is the most common exam pattern for serverless, near-real-time processing.
- **Other Consumers:** Custom applications using the AWS SDK and DynamoDB Streams API; the DynamoDB Streams Kinesis Adapter for applications using the Kinesis Client Library (KCL); and Amazon EventBridge Pipes for filtering/enriching stream events and routing them to supported targets.
- **Common downstream targets:** Amazon S3, another DynamoDB table, Amazon OpenSearch Service, Amazon SNS, Amazon SQS, and other services accessed by the consumer. These are not direct outputs of the stream itself; the consumer performs the integration.

### Security & IAM

**Lambda execution role / stream-reader permissions**

A Lambda consumer needs permission to read the stream. The key IAM actions are:

- `dynamodb:DescribeStream`
- `dynamodb:GetRecords`
- `dynamodb:GetShardIterator`
- `dynamodb:ListStreams`

Scope permissions to the stream ARN when possible, for example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:DescribeStream",
        "dynamodb:GetRecords",
        "dynamodb:GetShardIterator",
        "dynamodb:ListStreams"
      ],
      "Resource": "arn:aws:dynamodb:REGION:ACCOUNT_ID:table/TABLE_NAME/stream/*"
    }
  ]
}
```

- **Least privilege:** Grant stream-read permissions on the stream ARN separately from table-data permissions. A consumer that only needs the change log does not automatically need `GetItem`, `Query`, or `Scan` on the table.
- **Function permissions:** The Lambda execution role also needs permissions for anything the function itself does, such as writing to a target table, publishing to SNS, sending to SQS, writing to S3, or creating CloudWatch Logs.
- **Encryption:** DynamoDB Streams data is encrypted at rest as part of DynamoDB encryption at rest. Use IAM least privilege and protect stream consumers because `NEW_IMAGE`, `OLD_IMAGE`, and `NEW_AND_OLD_IMAGES` can expose sensitive item attributes.
- **Data minimization:** Select `KEYS_ONLY` when consumers need only item identifiers. Do not put secrets or unnecessary PII in stream images or application logs.
- **TTL deletion identification:** TTL-expired records include `userIdentity.type = "Service"` and `userIdentity.principalId = "dynamodb.amazonaws.com"` in the stream record. This can distinguish TTL-driven deletes from ordinary application deletes.

Sources: [IAM policy for stream-only access](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/iam-policy-read-stream-only.html), [Lambda stream permissions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/iam-policy-example-lamda-process-dynamodb-streams.html), [TTL and Streams](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ttl-expired-items.html).

### Reliability patterns for Lambda consumers

- **Idempotency:** Expect duplicate delivery and prevent duplicate side effects.
- **Partial batch response:** Configure `ReportBatchItemFailures` and return failed record identifiers so Lambda can retry only failed records rather than replaying the entire successful batch.
- **Bisect batch on error:** Enable `BisectBatchOnFunctionError` to split a failed batch into smaller batches, helping isolate a problematic record.
- **Failure destination:** Configure an on-failure destination (standard SQS queue or standard SNS topic) to retain information about records discarded after retry/age limits. A failure destination is not a substitute for fixing a poison-pill event or making processing idempotent.
- **Monitor lag:** Track the Lambda `IteratorAge` metric. A rising iterator age means the consumer is falling behind the stream.
- **Scale carefully:** Increase `ParallelizationFactor` up to 10 when higher processing concurrency is needed, while preserving ordering for each item. Ensure the function's downstream dependencies can handle the additional concurrency.

---

## 🎯 3. Exam Tellers & Distractor Triggers

- **Keyword Triggers:** `near-real-time item-level change capture`, `react to DynamoDB item changes`, `old and new images`, `trigger Lambda when an item changes`, `order changes for each item`, `process TTL-expired items`, `change data capture (CDC)`, `avoid polling or scanning the table`.

### Common Distractor Traps

- ❌ **Wrong:** DynamoDB Streams guarantees ordering across every record in the entire table. → ✅ **Why:** Ordering is guaranteed for changes to the **same item**, not globally across all table items.
- ❌ **Wrong:** Lambda processes each stream record exactly once. → ✅ **Why:** The stream record itself appears once in the stream, but Lambda event source mapping processing is **at least once**. Duplicate processing can occur; write idempotent handlers.
- ❌ **Wrong:** DynamoDB Streams retains records for several days or indefinitely. → ✅ **Why:** Retention is only **24 hours**. Use a durable destination such as S3 or another event-streaming design for longer retention.
- ❌ **Wrong:** Change `StreamViewType` directly while the stream remains enabled. → ✅ **Why:** Disable the current stream and create a new stream with the required view type; the ARN changes.
- ❌ **Wrong:** `NEW_IMAGE` contains both the previous and current item. → ✅ **Why:** `NEW_IMAGE` contains only the post-change item. Use `NEW_AND_OLD_IMAGES` for both.
- ❌ **Wrong:** `KEYS_ONLY` contains all attributes of the modified item. → ✅ **Why:** It contains only the item's key attributes.
- ❌ **Wrong:** A Lambda function is invoked directly by DynamoDB pushing an event. → ✅ **Why:** The Lambda event source mapping polls the stream and invokes the function with batches.
- ❌ **Wrong:** `GetRecords` can return 10,000 records per request. → ✅ **Why:** The low-level API returns at most **1 MB or 1,000 records** per call. The **10,000** maximum is the Lambda event-source-mapping batch-size setting, also subject to the 6 MB payload cap.
- ❌ **Wrong:** `LATEST` is always safest when creating or updating a Lambda event source mapping. → ✅ **Why:** Polling changes are eventually consistent; `LATEST` can miss records during setup/update. Choose `TRIM_HORIZON` when avoiding missed retained records is required.
- ❌ **Wrong:** Use DynamoDB Streams as a long-term audit archive. → ✅ **Why:** It is a 24-hour change log. Persist records to a durable destination for long-term retention.
- ❌ **Wrong:** A stream record is created for every `UpdateItem` call, even if no data changes. → ✅ **Why:** A no-op `PutItem` or `UpdateItem` does not create a stream record.

### DynamoDB Streams vs Similar Services

| Requirement | Best fit | Why |
|---|---|---|
| React to each DynamoDB item's changes in near-real time | **DynamoDB Streams** | Managed item-level change log integrated with the table |
| Keep a durable, replayable event stream and support broader streaming consumers | **Kinesis Data Streams** | Dedicated stream with configurable retention and streaming-consumer capabilities |
| Buffer messages between producers and workers; smooth bursts and decouple processing | **Amazon SQS** | Queue semantics, visibility timeout, and independent message retention |
| Publish one message to multiple subscribers | **Amazon SNS** | Pub/sub fan-out rather than a table change log |
| Route events between services with filtering and transformation | **Amazon EventBridge / EventBridge Pipes** | Event routing and integration features; Pipes can consume DynamoDB Streams and route to targets |
| Query the current item state | **DynamoDB GetItem / Query** | Streams represents changes, not a query interface for current table state |

---

## 🎴 4. Spaced Repetition Flashcards #flashcards/aws/dynamodb-streams

A company stores order records in DynamoDB. Whenever an order changes, a Lambda function must receive the entire item as it exists after the change. Which stream view type should the developer configure? A. `KEYS_ONLY` B. `OLD_IMAGE` C. `NEW_IMAGE` D. `NEW_AND_OLD_IMAGES` :: **C** — **Explanation:** C is correct because `NEW_IMAGE` contains the complete post-change item. A contains only keys; B contains the previous image; D contains both previous and new images and is unnecessary when only the current image is required.

A developer must compare an order's previous status with its new status after every update. Which DynamoDB Streams configuration meets this requirement with the required data in one record? A. `KEYS_ONLY` B. `NEW_IMAGE` C. `OLD_IMAGE` D. `NEW_AND_OLD_IMAGES` :: **D** — **Explanation:** D is correct because it captures both the before and after item images. A provides only keys; B omits the previous state; C omits the new state.

A Lambda function consumes a DynamoDB stream. The business requires that updates to the same item are processed in order, but it wants greater concurrency for unrelated items in the same shard. What should the developer configure? A. Increase `ParallelizationFactor` up to 10 B. Set `ParallelizationFactor` to 100 C. Add an SQS FIFO queue between DynamoDB and Lambda D. Enable global table replication :: **A** — **Explanation:** A is correct. Lambda supports a parallelization factor from 1 to 10 and groups records by partition key so changes to an individual item remain ordered while different partition keys can be processed concurrently. B exceeds the supported maximum; C adds an unnecessary component and does not configure stream-shard parallelization; D is unrelated to the stated requirement.

A team must process DynamoDB changes that occurred while its Lambda event source mapping was being created. Which starting position should it choose to reduce the risk of missing records that are still retained? A. `LATEST` B. `TRIM_HORIZON` C. `AT_SEQUENCE_NUMBER` D. `AFTER_SEQUENCE_NUMBER` :: **B** — **Explanation:** B is correct. For Lambda event source mappings, `TRIM_HORIZON` starts from the oldest available records and avoids the potential gap associated with eventually consistent polling setup. A can miss records during creation or update; C and D are low-level Streams iterator positions and are not supported Lambda `StartingPosition` values.

A custom application reads a DynamoDB stream directly using the `GetRecords` API. What is the maximum response size for one call? A. 6 MB or 10,000 records B. 1 MB or 1,000 records, whichever comes first C. 10 MB or 1,000 records D. 1 MB or 10,000 records :: **B** — **Explanation:** B is correct. The low-level `GetRecords` API returns at most 1 MB or 1,000 records, whichever limit is reached first. A confuses Lambda event-source batch limits with the low-level API; C and D use incorrect limits.

A Lambda function processes batches from a DynamoDB stream. Occasionally, a transient failure causes Lambda to retry records that the function had already processed successfully. Which design best prevents duplicate business actions? A. Increase the stream retention period B. Make the function idempotent using a stable event or business key C. Change the stream view type to `KEYS_ONLY` D. Set the batch size to 1 :: **B** — **Explanation:** B is correct. Lambda stream processing is at least once, so duplicate processing can occur. Idempotency prevents a repeated event from repeating a payment, notification, or other side effect. A is not configurable beyond the 24-hour stream retention; C changes record contents but not delivery semantics; D may reduce batch size but does not eliminate retries or duplicates.

A compliance application must archive DynamoDB item changes for several months. Which design is appropriate? A. Rely on DynamoDB Streams to retain every record for several months B. Increase `GetRecords` response size C. Consume the stream and persist the records to a durable destination such as Amazon S3 D. Disable and re-enable the stream every 24 hours :: **C** — **Explanation:** C is correct. DynamoDB Streams retains records for only 24 hours, so the application must consume and persist the changes to durable storage such as S3. A assumes unsupported long-term retention; B does not affect retention; D creates a new stream and does not provide a reliable archive.

A developer wants to change an enabled DynamoDB stream from `KEYS_ONLY` to `NEW_AND_OLD_IMAGES`. What should the developer do? A. Update the `StreamViewType` in place B. Change the Lambda batch size C. Disable the existing stream and enable a new stream with `NEW_AND_OLD_IMAGES`, then update consumers to the new stream ARN D. Recreate the DynamoDB table :: **C** — **Explanation:** C is correct. The view type cannot be edited on an existing stream. Disable and re-enable the stream with the required view type; DynamoDB assigns a new stream descriptor/ARN. A is unsupported; B only controls Lambda batch delivery; D is unnecessary and disruptive.

---

## 🛠️ 5. Practical Lab Log

- [ ] **CLI / SDK Command**: Enable a stream with both item images:

```bash
aws dynamodb update-table \
  --table-name Orders \
  --stream-specification StreamEnabled=true,StreamViewType=NEW_AND_OLD_IMAGES
```

- [ ] **CLI / SDK Command**: Retrieve the stream ARN from the table description:

```bash
aws dynamodb describe-table \
  --table-name Orders \
  --query 'Table.LatestStreamArn' \
  --output text
```

- [ ] **CLI / SDK Command**: List streams for the table:

```bash
aws dynamodbstreams list-streams --table-name Orders
```

- [ ] **CLI / SDK Command**: Describe the stream and its shards:

```bash
aws dynamodbstreams describe-stream --stream-arn STREAM_ARN
```

- [ ] **Lab Goal**: Create an `Orders` table, enable DynamoDB Streams with `NEW_AND_OLD_IMAGES`, and configure a Lambda event source mapping to process order changes. Log `eventName`, the order key, and selected old/new attributes. Verify `INSERT`, `MODIFY`, and `REMOVE` records. Then test duplicate-safe processing, `TRIM_HORIZON`, partial batch responses, and the `IteratorAge` metric.

**Suggested lab checks:**

1. Confirm the stream ARN appears in `DescribeTable` as `LatestStreamArn`.
2. Insert, update, and delete an item, then inspect the corresponding stream events.
3. Verify that `NEW_AND_OLD_IMAGES` exposes both images and that a no-op update does not create a change record.
4. Configure a Lambda event source mapping with a small batch size for testing, then test a controlled batch failure.
5. Observe retries and confirm that idempotency prevents duplicate side effects.

---

## 📝 6. Summary

DynamoDB Streams is the right choice when an application needs to react to **item-level changes in a DynamoDB table in near-real time**. It is especially useful with Lambda for serverless event-driven workflows, synchronization, notifications, and TTL-delete processing.

Remember these decision rules for the DVA-C03 exam:

- Choose **DynamoDB Streams + Lambda** when a DynamoDB item change should trigger downstream processing without application-managed polling.
- Choose `NEW_IMAGE` for the complete updated item, `OLD_IMAGE` for the previous item, and `NEW_AND_OLD_IMAGES` when a before/after comparison is required.
- Remember **24-hour retention**, **1 MB or 1,000 records per `GetRecords` call**, **15-minute shard iterator expiry**, and Lambda's **10,000-record batch-size maximum / 6 MB payload cap**.
- Ordering is **per item**, not global. Lambda processing is **at least once**, so handlers must be idempotent.
- Use `TRIM_HORIZON` when avoiding missed records during event-source-mapping creation or update is important.
- Use S3 or another durable store for long-term retention; use Kinesis Data Streams when broader streaming capabilities or longer configurable retention are required.
- Changing `StreamViewType` requires disabling and recreating the stream, which produces a new stream ARN.

**Exam mental model:** DynamoDB Streams captures the change; Lambda polls and processes it; the function performs the downstream action. The stream is not a permanent archive, not a global ordering mechanism, and not an exactly-once Lambda execution guarantee.
