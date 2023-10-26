**Board:** https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/labels/FinOps
# core-landing-zone
- contains the GKE cluster at $9-14/day
- if VPC flow logs are on - look at an additional $8-15/day depending on when free tier/month kicks off for >.5 TB of storage

# hub-env
- with core-landing-zone above 
- contains 3 GCE VMs at $24/day
- PAYG broken out is $50/day 