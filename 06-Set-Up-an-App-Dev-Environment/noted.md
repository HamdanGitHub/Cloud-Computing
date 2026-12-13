# Set Up an App Dev Environment – Notes

## 1. Cloud Storage

Cloud Storage is an object storage service used to store files and unstructured data.

Important concepts:

- Bucket: Container used to store objects.
- Object: A file stored inside a bucket.
- Storage Class: Determines storage cost and access characteristics.
- Location: Defines where bucket data is stored.

Useful commands:

```bash
# Create a bucket
gcloud storage buckets create gs://BUCKET_NAME

# List buckets
gcloud storage buckets list

# Upload a file
gcloud storage cp sample.txt gs://BUCKET_NAME/

# List objects
gcloud storage ls gs://BUCKET_NAME

# Download a file
gcloud storage cp gs://BUCKET_NAME/sample.txt .

# Delete an object
gcloud storage rm gs://BUCKET_NAME/sample.txt
```

## 2. Identity and Access Management (IAM)

IAM controls who can access Google Cloud resources and what actions they can perform.

Important concepts:

- Principal: User or identity requesting access.
- Role: Collection of permissions.
- Permission: Allows a specific action.
- Policy: Defines access rules for resources.

Common roles:

| Role | Description |
|---|---|
| Viewer | Read-only access |
| Editor | View and modify resources |
| Owner | Manage resources and access permissions |

Example command:

```bash
# View IAM policy
gcloud projects get-iam-policy PROJECT_ID
```

## 3. Cloud Functions

Cloud Functions is a serverless compute service used to execute code in response to events.

Common uses:

- Processing uploaded files.
- Responding to application events.
- Automating tasks.
- Running background processes.

## 4. Pub/Sub

Pub/Sub is a messaging service that allows applications to communicate asynchronously.

Important concepts:

- Topic: Receives published messages.
- Subscription: Receives messages from a topic.
- Publisher: Sends messages.
- Subscriber: Receives messages.

Example commands:

```bash
# Create a topic
gcloud pubsub topics create my-topic

# List topics
gcloud pubsub topics list

# Create a subscription
gcloud pubsub subscriptions create my-subscription \
--topic=my-topic

# Publish a message
gcloud pubsub topics publish my-topic \
--message="Hello Google Cloud"

# Pull messages
gcloud pubsub subscriptions pull my-subscription \
--auto-ack
```

## 5. Event-Driven Applications

An event-driven application performs actions when specific events occur.

Example workflow:

1. A file is uploaded to Cloud Storage.
2. An event is generated.
3. A Cloud Function processes the event.
4. Pub/Sub can distribute messages to other services.
5. Other application components respond to the message.

## 6. Important Concepts

- Cloud Storage stores objects and files.
- IAM manages access to cloud resources.
- Cloud Functions provides serverless execution.
- Pub/Sub enables asynchronous messaging.
- Event-driven architecture connects services through events.

## Key Takeaways

These services provide the basic building blocks for creating cloud-based applications without managing all the underlying infrastructure.

