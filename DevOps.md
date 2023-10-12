
# Onboarding to GCP
## Full Automation
- All up: bootstrap project creation, GKE cluster creation, LZ packages deployment
- All down: (more of a developer workflow)
## New GCP Organization

# Setup/Deployment
## 1 - Bootstrap Project
## 2 - KCC GKE Cluster Deployment
## 3 - KCC LZ V2 Package Deployments

# Deletion/Teardown
## Deleting an individual GCP service
## Deleting KCC Packages
## Deleting the KCC GKE cluster
## Stopping/Restarting the KCC GKE cluster
# Workarounds/Triage
# Developer / DevOps Throughput

## Developer Configuration - Relaxed Constraints
The landing zone comes up with near production level constraints - it helps to turn off most of these during development.

### Organization Policy Overrides
Ref: https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/issues/550

Organization policies like the resource location restriction **constraints/gcp.resourceLocations** in https://console.cloud.google.com/iam-admin/orgpolicies/gcp-resourceLocations needs an override at the org, folder or project level if you are experimenting with resource in other regions.

The following kcc based services account has write access to organization policies
```
policies-sa@kcc-kls-cluster3.iam.gserviceaccount.com
policies-sa
Organization Policy Administrator
```
However if you wish to have more than list rights on your own user identity account add the following role to your user.
**roles/orgpolicy.policyAdmin**

Before....

<img width="994" alt="Screenshot 2023-10-12 at 2 18 33 PM" src="https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/assets/94715080/6f2804ed-385d-4cfc-8ccb-5ad8714dbb3c">

#### GCloud
```
gcloud projects add-iam-policy-binding $PROJECT_ID --member=user:$USER_EMAIL --role=roles/orgpolicy.policyAdmin
or
gcloud organizations add-iam-policy-binding $ORG_ID --member=user:$USER_EMAIL --role=roles/orgpolicy.policyAdmin
```
#### Console
<img width="524" alt="Screenshot 2023-10-12 at 2 18 17 PM" src="https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/assets/94715080/322655cf-b115-466f-9767-0cb8a7fcb194">

<img width="799" alt="Screenshot 2023-10-12 at 2 20 02 PM" src="https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/assets/94715080/54053cc6-ddd7-4590-909b-ff62c296565f">


# Workflow Examples
## Developer Workflows
# Links