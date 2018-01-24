Most materiel described in this page references from [Google Cloud Pub/Sub Documentation](https://cloud.google.com/pubsub/docs/).

## Pub/Sub concepts
Google Cloud Pub/Sub could be thought as a Slack for applications - message change between applications.
### [Pub/Sub concepts and message flow](https://cloud.google.com/pubsub/docs/overview#concepts)
![](https://cloud.google.com/pubsub/images/pub_sub_flow.svg)

### [Subscription with Push/Pull Delivery](https://cloud.google.com/pubsub/docs/subscriber#push_pull)
![](https://cloud.google.com/pubsub/images/push_pull.svg)

## Batch Data Ingestion Flow
![](https://drive.google.com/uc?id=0B78KhWqVkVmtTjhfX1ZHaFkteEE)

### Customer Bucket Notification
![](https://drive.google.com/uc?id=0B78KhWqVkVmteGxtWWNHY3dEUWc)

## Notification Configuration and Consumption
### [Applying notification to a bucket](https://cloud.google.com/storage/docs/reporting-changes#enabling) with [gsutil](https://cloud.google.com/storage/docs/gsutil/commands/notification)
`$ gsutil notification create -t bucket_ven-custs -f json gs://${BUCKET NAME}`
```
Created Cloud Pub/Sub topic ${TOPIC_NAME}
Created notification config projects/_/buckets/ven-cust-gohappy/notificationConfigs/16
```

### Subscriptions creation with [gcloud](https://cloud.google.com/sdk/gcloud/reference/beta/pubsub/)
`$ gcloud beta pubsub subscriptions create pull_bucket_ven-custs --topic bucket_ven-custs`
```
Created subscription [${SUBSCRIPTIONS_NAME}]
```

### Pull subscription
`gcloud beta pubsub subscriptions pull --auto-ack ${SUBSCRIPTIONS_NAME}`
```
Listed 0 items
```
None of items due to  the bucket haven't been changed of since the latest pull.

### [Listing notification configurations for a bucket](https://cloud.google.com/storage/docs/reporting-changes#listing)
`gsutil notification list gs://${BUCKET_NAME}`
```
projects/_/buckets/${BUCKET_NAME}/notificationConfigs/${SERIAL_NUM}
        Cloud Pub/Sub topic: projects/${PROJECT}/topics/${TOPIC_NAME}
```

### [Removing the bucket notification](https://cloud.google.com/storage/docs/reporting-changes#removing)
`gsutil notification delete projects/_/buckets/${BUCKET_NAME}/notificationConfigs/${SERIAL_NUM}`

## Reference
* [Cloud Pub/Sub Notifications for Google Cloud Storage](https://cloud.google.com/storage/docs/pubsub-notifications)
  * [Event types](https://cloud.google.com/storage/docs/pubsub-notifications#events)
* [Registering Object Changes](https://cloud.google.com/storage/docs/reporting-changes)
* [Configure object change notification via gsutil Command-Line Tool](https://cloud.google.com/storage/docs/reporting-changes)
* [Cloud Pub/Sub Using the gcloud Command-Line Tool](https://cloud.google.com/pubsub/docs/quickstart-cli)
* [Cloud Pub/Sub Client Libraries](https://cloud.google.com/pubsub/docs/reference/libraries#client-libraries-install-python)
  * [PubSub python client returning StatusCode.UNAVAILABLE](https://stackoverflow.com/questions/46788681/google-pubsub-python-client-returning-statuscode-unavailable)
  * [PubSub Subscriber does not catch & retry UNAVAILABLE errors](https://github.com/GoogleCloudPlatform/google-cloud-python/issues/4234)
  * [PubSub Subscriber: CPU Usage eventually spikes to 100%](https://github.com/GoogleCloudPlatform/google-cloud-python/issues/4600)
* [Google API Client Libraries](https://developers.google.com/api-client-library/) - Google Cloud Pub/Sub API
  * [APIs Explorer - Google Cloud Pub/Sub API v1](https://developers.google.com/apis-explorer/#p/pubsub/v1/)
  * [cloud-pubsub-samples-python](https://github.com/GoogleCloudPlatform/cloud-pubsub-samples-python/blob/master/cmdline-pull/pubsub_sample.py)
