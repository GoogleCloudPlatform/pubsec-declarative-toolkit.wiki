
# Architecture
The SSC/GCP KCC Landing Zone is a collection of packages that together deploy a core landing zone along with 1 or more client landing zones around a shared VPC and service projects.

Branch

![image](https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/assets/24765473/63f61504-8cdb-4409-ac7e-271673689478)


## Links
- see diagrams in https://github.com/ssc-spc-ccoe-cei/gcp-documentation/tree/main/Architecture/img
- https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/issues/737
- slide 7 of https://docs.google.com/presentation/d/1Ztqn7G2rWFlssVwC7r5Xl-WFSFCbVo6MoHJffrXScmw/edit#slide=id.g18837ac3d5a_0_0
- older LZ V1 proposed architecture - https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/dev/solutions/landing-zone/architecture.md#low-level-zoning-diagram
- https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/docs/landing-zone-v2/architecture.md

# Inventory

## Landing Zone GCP Services Inventory

<img width="1191" alt="Screenshot 2024-02-19 at 22 22 11" src="https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/assets/24765473/35afe8a2-7a84-4b04-9967-f5b757b1fe9a">


## Landing Zone Package Dependencies

These are the dependencies on the Landing Zone packages in https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/tree/main/solutions.
There are direct/deploy-time and indirect/runtime dependencies (required/optional).  The following diagram is the direct dependences.
For example the hub-env deployment needs the networking-sa service account defined in core-landing-zone.
An example of a indirect optional package is the org-policies folder in any package - it is optional for development but recommended for production.

- core-landing-zone https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/tree/main/solutions/core-landing-zone
- client-setup - https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/tree/main/solutions/client-setup
- client-landing-zone - https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/tree/main/solutions/client-landing-zone
- client-project-setup - https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/tree/main/solutions/client-project-setup
- guardrails - https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/tree/main/solutions/guardrails



```mermaid
graph LR;
    style LZV2 fill:#44f,stroke:#f66,stroke-width:2px,color:#fff,stroke-dasharray: 5 5
    %% mapped and documented
    project/hub-env-->core-landing-zone;
    client-setup;
    client-setup-->dns-project;
    client-setup-->kcc-management-project;
    client-landing-zone-->client-setup;
    client-project-setup-->client-landing-zone;
    client-project-setup-->client-management-project;
    gatekeeper-policies;

    kcc-management-project;
    core-landing-zone-->kcc-management-project;
    dns-project-->core-landing-zone;
    logging-project-->core-landing-zone;
    client-management-project-->client-setup;
    host-project-->client-landing-zone;
    

```
[mermaid - diagrams as code](https://mermaid-js.github.io/mermaid/#/flowchart?id=graph)

### Full client package structure
<img width="919" alt="Screenshot 2024-02-13 at 23 20 41" src="https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/assets/24765473/6def5dd9-89c7-4180-9a52-999675298978">

### Package: core-landing-zone
#### Log Sinks
<img width="696" alt="Screenshot 2024-01-31 at 11 46 20" src="https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/assets/24765473/5da7bcc3-dac3-4edb-82d2-11c903cc7902">

### Package: client-setup
https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/docs/landing-zone-v2/onboarding-client.md#add-client-setup-package

### Package: client-landing-zone
https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/docs/landing-zone-v2/onboarding-client.md#add-the-client-landing-zone-package 

- Note: PSC forwarding rule gcloud addition https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/issues/823


**Resource manager view** for combined (core-landing-zone, client-setup and client-landing-zone)

<img width="1553" alt="Screenshot 2024-02-13 at 13 34 26" src="https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/assets/24765473/5dc26d24-9ed5-4d5b-be5d-535c554e94df">

## Package: client-project-setup
- client-project-setup - https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/tree/main/solutions/client-project-setup

## Package: projects/hub-env
- IaaS security - not serverless Firewall Plus

## Package: gatekeeper-policies

# Alternative Landing Zones
- see all CSP landing zones known in https://github.com/orgs/CloudLandingZone/repositories?type=all
- Public Sector PBMM Landing Zone V3 (Terraform) based on the TEF V4 (202403+) https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding off https://github.com/terraform-google-modules/terraform-example-foundation see https://cloud.google.com/architecture/security-foundations

- Managed by SSC Public Sector PBMM Landing Zone V2 (Kubernetes Config Controller) (202205+) - https://github.com/ssc-spc-ccoe-cei/gcp-documentation/blob/main/Landing%20Zone%20Operations/Building.md
- Public Sector PBMM Landing Zone V2 (Kubernetes Config Controller) (202205+) - https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/tree/main/docs/landing-zone-v2
- Public Sector PBMM Landing Zone V1 (Terraform) based on the TEF V1 (deprecated 202403) - https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/tree/main/z_2024_v020_pre_tef_v4
