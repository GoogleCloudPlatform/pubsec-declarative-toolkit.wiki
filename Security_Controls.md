# Controls
- Issue ID label filter - https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity-controls
- ITSG-33 Controls Details are available at the 2015 version of https://www.cyber.gc.ca/sites/default/files/cyber/publications/itsg33-ann4a-1-eng.pdf
- see https://cloud.google.com/architecture/configure-networks-fedramp-dod-google-cloud

## Controls Coverage
pending: GCP Service extraction into securitycontrols.md https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/issues/746
Use the new "All Products" page for a list of Google Cloud Services https://console.cloud.google.com/products


### Controls to Code Mappings
(From generated source - 20231128)
- **https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/client-landing-zone/securitycontrols.md**
- **https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/client-project-setup/securitycontrols.md**
- **https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/client-setup/securitycontrols.md**
- **https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/core-landing-zone/securitycontrols.md**
- solutions/experimentation/client-landing-zone
- solutions/experimentation/admin-folder
- https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/experimentation/client-project/securitycontrols.md
- solutions/experimentation/core-landing-zone
- solutions/gatekeeper-policies (missing)
- - SI-10, SC-28, AC-3(9) in https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/gatekeeper-policies/guardrails/05-data-location/template.yaml#L18
- - CM-5(1) https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/gatekeeper-policies/guardrails/12-cloud-market-place/constraint.yaml#L17
- https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/gke/configconnector/gke-admin-proxy/securitycontrols.md
- https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/gke/configconnector/gke-cluster-autopilot/securitycontrols.md
- https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/gke/configconnector/gke-defaults/securitycontrols.md
- https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/gke/configconnector/gke-setup/securitycontrols.md
- https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/gke/configconnector/gke-workload-identity/securitycontrols.md
- https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/gke/kubernetes/cluster-defaults/securitycontrols.md
- https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/gke/kubernetes/namespace-defaults/securitycontrols.md
- solutions/guardrails-policies (missing)
- solutions/guardrails
- https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/ids/securitycontrols.md
- solutions/kcc-namespaces (ok - kcc platform)
- solutions/legacy (skip)
- **https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/project/hub-env/securitycontrols.md**
- https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/project/project-experimentation/securitycontrols.md
- https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/project/spoke-unclass-env/securitycontrols.md
- solutions/vertexai/ai-experimentation (ok)

(From yaml comments)

(From KRM tagging)

### Controls to GCP Services Mappings
### Controls to Landing Zone Deployment Runtime Inventory
- Screen captures of the landing zone inventory requires a live landing zone deployed with at least the base packages configuration detailed in https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/wiki/DevOps#landing-zone-package-dependencies

### 


## Recommended Security Controls List
`Category + count` | `Controls subset P1=**bold** P2=_italic_` | `Inherited Controls` | `Guardrails Additional + `
 --- | --- | --- | ---
AC 28 P1=7 P2=17 | **AC-2** _[AC-2(2)](#secondary-reference---security-controls-list)_ _AC-2(3)_ _AC-2(4)_ AC-2(10) **[AC-3](#secondary-reference---security-controls-list)** _AC-3(4)_ **AC-3(7)** **AC-3(9)** **[AC-4](#secondary-reference---security-controls-list)** AC-4(21) AC-6(10) **AC-7** **AC-8** _AC-9_ _AC-9(3)_ _AC-10_ _AC-11_ _AC-11(1)_ [AC-12](#secondary-reference---security-controls-list) _AC-16(2)_ _AC-16(4)_ _AC-16(5)_ _AC-17(1)_ _AC-17(2)_ _AC-17(3)_ _AC-17(100)_ _AC-18(1)_ |  |  
AU 16 P1=3 P2=13 | **[AU-3](#secondary-reference---security-controls-list)** _AU-3(1)_ **AU-4(1)** _AU-5_ _AU-5(1)_ _AU-6(4)_ _AU-7_ _AU-7(1)_ _AU-7(2)_ **AU-8** _AU-8(1)_  (_AU-9_ P1?) _AU-9(2)_ (_AU-12_ P1?) _AU-12(1)_ _AU-12(2)_ |  | 
CA 1 P3=1 | _CA-9(1)_(P3) |  | 
CM 3 P2=2 P3=1 | _CM-5(1)_ _CM-11(1)_ _CM-11(2)_(P3) |  | 
CP 1 P3=1 | _CP-11_(P3) |  | 
IA 16 P1=5 P2=8 | **[IA-2](#secondary-reference---security-controls-list)** **IA-2(1)** IA-2(3) IA-2(6) _IA-2(8)_ _IA-2(9)_ _IA-2(11)_ **IA-3** _IA-3(1)_ **IA-5(1)** _IA-5(2)_ IA-5(11) _IA-5(13)_ (from P1) **IA-6** _IA-7_ _IA-8_ (from P1) |  | 
MA 1 P3=1 | _MA-4(6)_(P3) |  | 
MP 1 P2=1 | _MP-5(4)_ |  | 
RA 1 | RA-5(5) |  | 
SC 28 P1=7 P2=12 P3=4 | **SC-2** _SC-2(1)_ SC-4 **SC-5** _SC-5(2)_ **SC-7(5)** _SC-7(7)_ _SC-7(8)_ **SC-7(9)** _SC-7(11)_ _SC-7(18)_ **SC-8** _SC-8(1)_ _SC-10_(P3) _[SC-13](#secondary-reference---security-controls-list)_(P3) _SC-15_(P3) _SC-18(1)_ _SC-18(3)_ _SC-18(4)_ SC-20 _SC-22_(P3) _SC-23_ SC-23(1) _SC-23(3)_ **SC-24** **[SC-28](#secondary-reference---security-controls-list)** _SC-28(1)_ SC-39 |  | 
SI 11 P2=8 P3=3 | _SI-3(2)_ _SI-3(4)_ _SI-3(7)_(P3) _SI-4(4)_ _SI-4(5)_ _SI-4(7)_ _SI-7(1)_ _SI-8(2)_ _SI-10_(P3) _SI-11_(P3) _SI-16_ |  | 

#### Controls Summary
- refer to https://www.cyber.gc.ca/sites/default/files/cyber/publications/itsg33-ann4a-1-eng.pdf
- 107 Controls
- P1 = 22
- P2 = 61
- P3 = 11 = CA-9(1) CM-11(2) CP-11 MA-6 SC-10 SC-13 SC-15 SC-22 SI-3(7) SI-10 SI-11
- Uncategorized = 13
- secondary reference (hyperlinked) overlap = 8 = AC-2(2) AC-3 AC-4 AC-12 AU-3 IA-2 SC-13 SC-28

### Code to Controls Mapping
V20231128


 `Yaml Code` | `Controls` 
 --- | --- 
 a | b

### Controls to Code Mapping
V20231128


 `Controls` | `Yaml Code` 
 --- | --- 
 **AC-2** | [1]()
 _[AC-2(2)](#secondary-reference---security-controls-list)_ | [1]()
 _AC-2(3)_ | [1]()
 _AC-2(4)_ | [1]()
 AC-2(10) | [1]()
 **[AC-3](#secondary-reference---security-controls-list)** | [1]()
 _AC-3(4)_ | [1]()
 **AC-3(7)** | [1]()
 **AC-3(9)** | [1](https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/client-landing-zone/client-folder/firewall-policy/rules/defaults.yaml#L20)
 **[AC-4](#secondary-reference---security-controls-list)** | [1](https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/client-landing-zone/client-folder/firewall-policy/rules/defaults.yaml#L20)
 AC-4(21) | [1](https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/client-landing-zone/client-folder/firewall-policy/rules/defaults.yaml#L20)
 AC-6(10) | [1]()
 **AC-7** | [1]()
 **AC-8** | [1]()
 _AC-9_ | [1]()
 _AC-9(3)_ | [1]()
 _AC-10_ | [1]()
 _AC-11_ | [1]()
 _AC-11(1)_ | [1]()
 [AC-12](#secondary-reference---security-controls-list) | [1]()
 _AC-16(2)_ | [1]()
 _AC-16(4)_ | [1]()
 _AC-16(5)_ | [1]()
 _AC-17(1)_ | [1]()
 _AC-17(2)_ | [1]()
 _AC-17(3)_ | [1]()
 _AC-17(100)_ | [1]()
 _AC-18(1)_ | [1]()
 **[AU-3](#secondary-reference---security-controls-list)** | [1]()
 _AU-3(1)_ | [1]()
 **AU-4(1)** | [1]()
 _AU-5_ | [1]()
 _AU-5(1)_ | [1]()
 _AU-6(4)_ | [1]()
 _AU-7_ | [1]()
 _AU-7(1)_ | [1]()
 _AU-7(2)_ | [1]()
 **AU-8** | [1]()
 _AU-8(1)_ | [1]()
 (_AU-9_ P1?) | [1]()
 _AU-9(2)_ | [1]()
 (_AU-12_ P1?) | [1]()
 _AU-12(1)_ | [1]()
 _AU-12(2)_ | [1]()
 _CA-9(1)_(P3) | [1]()
 _CM-5(1)_ | [1]()
 _CM-11(1)_ | [1]()
 _CM-11(2)_(P3) | [1]()
 _CP-11_(P3) | [1]()
 **[IA-2](#secondary-reference---security-controls-list)** | [1]()
 **IA-2(1)** | [1]()
 IA-2(3) | [1]()
 IA-2(6) | [1]()
 _IA-2(8)_ | [1]()
 _IA-2(9)_ | [1]()
 _IA-2(11)_ | [1]()
 **IA-3** | [1]()
 _IA-3(1)_ | [1]()
 **IA-5(1)** | [1]()
 _IA-5(2)_ | [1]()
 IA-5(11) | [1]()
 _IA-5(13)_ (from P1) | [1]()
 **IA-6** | [1]()
 _IA-7_ | [1]()
 _IA-8_ (from P1) | [1]()
 _MA-4(6)_(P3) | [1]()
 _MP-5(4)_ | [1]()
 RA-5(5) | [1]()
 **SC-2** | [1]()
 _SC-2(1)_ | [1]()
 SC-4 | [1]()
 **SC-5** | [1]()
 _SC-5(2)_ | [1]()
 **SC-7(5)** | [1](https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/client-landing-zone/client-folder/firewall-policy/rules/defaults.yaml#L20)
 _SC-7(7)_ | [1]()
 _SC-7(8)_ | [1](https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/client-landing-zone/client-folder/firewall-policy/rules/defaults.yaml#L20)
 **SC-7(9)** | [1](https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/client-landing-zone/client-folder/firewall-policy/rules/defaults.yaml#L20)
 _SC-7(11)_ | [1](https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/client-landing-zone/client-folder/firewall-policy/rules/defaults.yaml#L20)
 _SC-7(18)_ | [1]()
 **SC-8** | [1]()
 _SC-8(1)_ | [1]()
 _SC-10_(P3) | [1]()
 _[SC-13](#secondary-reference---security-controls-list)_(P3) | [1]()
 _SC-15_(P3) | [1]()
 _SC-18(1)_ | [1]()
 _SC-18(3)_ | [1]()
 _SC-18(4)_ | [1]()
 SC-20 | [1]()
 _SC-22_(P3) | [1](https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/client-landing-zone/client-folder/standard/applications-infrastructure/host-project/network/psc/google-apis/dns.yaml#L18) [2](https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/client-landing-zone/client-folder/standard/applications-infrastructure/host-project/network/psc/google-apis/dns.yaml#L38)
 _SC-23_ | [1]()
 SC-23(1) | [1]()
 _SC-23(3)_ | [1]()
 **SC-24** | [1]()
 **[SC-28](#secondary-reference---security-controls-list)** | [1]()
 _SC-28(1)_ | [1]()
 SC-39 | [1]()
 _SI-3(2)_ | [1]()
 _SI-3(4)_ | [1]()
 _SI-3(7)_(P3) | [1]()
 _SI-4(4)_ | [1]()
 _SI-4(5)_ | [1]()
 _SI-4(7)_ | [1]()
 _SI-7(1)_ | [1]()
 _SI-8(2)_ | [1]()
 _SI-10_(P3) | [1]()
 _SI-11_(P3) | [1]()
 _SI-16_ | [1]()

### Service to Controls Mappings

 `Package` |  `Module` |`File` | `Code - Kind` | `Controls`
 --- | --- | --- | --- | ---  
[client-landing-zone](https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/tree/main/solutions/client-landing-zone) | [client-folder/firewall-policy/rules](https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/tree/main/solutions/client-landing-zone/client-folder/firewall-policy/rules) | [defaults](https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/client-landing-zone/client-folder/firewall-policy/rules/defaults.yaml) | [computeFirewallPolicyRule](https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/client-landing-zone/client-folder/firewall-policy/rules/defaults.yaml#L20) [2](https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/client-landing-zone/client-folder/firewall-policy/rules/defaults.yaml#L47) [3](https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/client-landing-zone/client-folder/firewall-policy/rules/defaults.yaml#L75) [4](https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/client-landing-zone/client-folder/firewall-policy/rules/defaults.yaml#L103) | AC-3(9), AC-4, AC-4(21), SC-7(5), SC-7(8), SC-7(9), SC-7(11) 
 [client-landing-zone](https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/client-landing-zone/) | [client-folder/standard/applications-infrastructure/host-project/network/psc/google-apis](https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/tree/main/solutions/client-landing-zone/client-folder/standard/applications-infrastructure/host-project/network/psc/google-apis) | [dns.yaml](https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/client-landing-zone/client-folder/standard/applications-infrastructure/host-project/network/psc/google-apis/dns.yaml) | [DNSManagedZone](https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/client-landing-zone/client-folder/standard/applications-infrastructure/host-project/network/psc/google-apis/dns.yaml#L18) | SC-22
 | | | |  [DNSRecordSet](https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/solutions/client-landing-zone/client-folder/standard/applications-infrastructure/host-project/network/psc/google-apis/dns.yaml#L38) | SC-22
 | | | |

### Controls

#### SC-22: 



## Security Controls to Code Mappings

## Security Controls to GCP Services Mappings


# History
https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/issues/560


## 20231027
Check removed files
```
 delete mode 100644 solutions/client-landing-zone/client-folder/standard/applications-infrastructure/host-project/securitycontrols.md
 delete mode 100644 solutions/client-landing-zone/logging-project/securitycontrols.md
 delete mode 100644 solutions/core-landing-zone/lz-folder/audits/logging-project/securitycontrols.md
```

## Todo

Example visuals for extract and/or live compliance dashboard

- d3js.org based or mermaid in-line-repo markup (generated) in https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/wiki/Security_Controls

- https://observablehq.com/@kerryrodden/sequences-sunburst
- https://d3js.org/
- https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/blob/main/docs/google-cloud-security-controls.md#controls-coverage
- https://mermaid.js.org/#/flowchart?id=graph
- see https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/blob/main/docs/google-cloud-security-controls.md


# Links
  - https://cloud.google.com/security/compliance/fedramp
  - detailed ITSG-33 (2014) https://cyber.gc.ca/en/guidance/annex-2-information-system-security-risk-management-activities-itsg-33
  - detailed ITSG-33 (2015) https://www.cyber.gc.ca/sites/default/files/cyber/publications/itsg33-ann4a-1-eng.pdf
  - summary ITSG-33 https://cyber.gc.ca/en/guidance/annex-4-identification-control-elements-security-controls-itsg-41
  - AU-2 AU-3 AU-4 AU-5 AU-16 via cloud logging fedramp compliance https://cloud.google.com/blog/products/identity-security/5-must-know-security-and-compliance-features-in-cloud-logging
  - COM https://ssc-clouddocs.canada.ca/s/com?language=en_US
  - https://cloud-services-infonuagiques.canada.ca/
  - https://cloud.google.com/blog/products/identity-security/expanding-gke-posture-policy-controller-violations-now-in-security-command-center
  - https://blog.google/technology/safety-security/why-were-committing-10-billion-to-advance-cybersecurity/

