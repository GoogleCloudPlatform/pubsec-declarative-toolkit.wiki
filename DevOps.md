# Developer / DevOps Throughput

## Developer Configuration - Relaxed Constraints
The landing zone comes up with near production level constraints - it helps to turn off most of these during development.

### Organization Policy Overrides
Organization policies like the resource location restriction **constraints/gcp.resourceLocations** in https://console.cloud.google.com/iam-admin/orgpolicies/gcp-resourceLocations needs an override at the org, folder or project level if you are experimenting with resource in other regions.
The following kcc based services account has write access to organization policies
```
policies-sa@kcc-kls-cluster3.iam.gserviceaccount.com
policies-sa
Organization Policy Administrator
```
However if you wish to have more than list rights on your own user identity account add the following role to your user.
**roles/orgpolicy.policyAdmin**

```
gcloud projects add-iam-policy-binding $PROJECT_ID --member=user:$USER_EMAIL --role=roles/orgpolicy.policyAdmin
or
gcloud organizations add-iam-policy-binding $ORG_ID --member=user:$USER_EMAIL --role=roles/orgpolicy.policyAdmin
```
