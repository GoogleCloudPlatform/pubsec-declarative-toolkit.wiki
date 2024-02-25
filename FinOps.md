**Board:** https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/labels/FinOps

# KCC management project
- $13 to $15.40/day with discounts down to $9.41-$11.43/day for a GKE cluster with 3.6vCores and 13G ram (all client packages installed)

Cluster with 1 package clz installed
<img width="1243" alt="Screenshot 2024-02-16 at 11 08 09" src="https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/assets/24765473/25623bfc-258c-4238-b250-8217a9205713">

Cluster with 4 packages clz + 4 client
<img width="1270" alt="Screenshot 2024-02-16 at 11 56 05" src="https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/assets/24765473/19047cd2-ffbb-472e-bc22-424710785d09">


# core-landing-zone
- contains the GKE cluster at $9-14/day
- if VPC flow logs are on - look at an additional $8-15/day depending on when free tier/month kicks off for >.5 TB of storage

# client-setup
# client-landing-zone
- net-host-project-<client-name> = $0.36US/day in idle state
# client-project-setup

# hub-env
- with core-landing-zone above 
- contains 3 GCE VMs at $24/day or $13/day on the N4's in the gcp-demo
- PAYG broken out is $50/day - make sure to use BYOL

<img width="322" alt="Screenshot 2024-02-25 at 15 23 44" src="https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/assets/24765473/4525645b-3f9c-4baf-8591-a34322823684">


# Remaining Quotas
## Quota for Compute VM and GPU

https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/issues/590#issuecomment-1792643614

you can point DND to the jira above or copy/paste to them

print quota with (total - inuse)

```
michael@cloudshell:~/metrics (bigquery-ol)$ gcloud compute regions describe us-central1 --format=json | jq --raw-output ".quotas[]  | .metric , (.limit-.usage|tostring) "

....
NVIDIA_L4_GPUS
1
PREEMPTIBLE_NVIDIA_L4_GPUS
1
COMMITTED_NVIDIA_L4_GPUS
1


```


target a specific metric
```
michael@cloudshell:~/metrics (bigquery-ol)$ gcloud compute regions describe us-central1 --format=json | jq --raw-output ".quotas[] | select (.metric==\"COMMITTED_NVIDIA_L4_GPUS\") | .metric , (.limit-.usage|tostring) " 


COMMITTED_NVIDIA_L4_GPUS
1

```