# Controls
- Issue ID label filter - https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity-controls
- ITSG-33 Controls Details are available at the 2015 version of https://www.cyber.gc.ca/sites/default/files/cyber/publications/itsg33-ann4a-1-eng.pdf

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


## Secondary Reference - Security Controls List
- 31 (15 guardrails) + 10 + 25 = 66 (guardrails subset = 48)

 `Category` | `31 Controls highlighted 20 P1 in bold, 11 P2- in italic GR + ` | `10 Extended/Inherited Controls` | `25 Guardrails Additional + `
 --- | --- | --- | --- 
AC _5_ | **[+AC-2](#0020ac-2account-management)** **[+AC-3](#0110ac-3access-enforcement)** **[+AC-4](#0120ac-4information-flow-enforcement)** **[+AC-6](#0150ac-6least-privilege)** _[AC-12](#0260ac-12session-termination)_ | _[AC-17(1)](#0290ac-171remote-access--automated-monitoring--control)_ | [+AC-5](#0140ac-5separation-of-duties) [+AC-6(5)](#0180ac-65least-privilege--privileged-accounts) [+AC-6(10)](#0200ac-610least-privilege--prohibit-non-privileged-users-from-executing-privileged-functions) [+AC-7](#0210ac-7unsuccessful-logon-attempts) [+AC-9](#0225ac-9previous-logon---access---notification) +AC‑19 +AC‑20(3)
AT _1_ | **[AT-3](#0470at-3role-based-security-training)** |  |
AU _4_ | **[+AU-2](#0500au-2audit-events)** **[+AU-3](#0520au-3content-of-audit-records)** **[+AU-6](#0580au-6audit-review-analysis-and-reporting)** _[AU-13](#0745au-13monitoring-for-information-disclosure)_ | _[+AU-9](#0700au-9protection-of-audit-information)_ _[+AU-12](#0740au-12audit-generation)_ | _[+AU-8](#0680au-8time-stamps)_ [+AU-9(4)](#0720au-94protection-of-audit-information--access-by-subset-of-privileged-users)
CA _1_ | **[CA-3](#0800ca-3system-interconnections)** |  |
CM _1_ | **[+CM-2](#0930cm-2baseline-configuration)** | _[+CM-8](#1140cm-8information-system-component-inventory)_ | [+CM-3](#0980cm-3configuration-change-control) [+CM-4](#1020cm-4security-impact-analysis) [+CM-5](#1030cm-5access-restrictions-for-change)
IA _2_ | **[+IA-2](#2100ia-2identification-and-authentication-organizational-users)** **[+IA-5](#2240ia-5authenticator-management)** | **[+IA-2(1)](#2110ia-21identification-and-authentication-organizational-users--network-access-to-privileged-accounts)** _[+IA-2(2)](#2120ia-22identification-and-authentication-organizational-users--multi-factor-authentication)_ | [+IA-2(11)](#2180ia-211identification-and-authentication-organizational-users--remote-access----separate-device) [+IA-4](#2200ia-4identifier-management) [+IA-5(1)](#2250ia-51authenticator-management--password-based-authentication) [+IA-5(6)](#2290ia-56authenticator-management--protection-of-authenticators) [+IA-5(7)](#2300ia-57authenticator-management--no-embedded-unencrypted-static-authenticators) [+IA-5(13)](#2340ia-513authenticator-management) [+IA-6](#2360ia-6authenticator-feedback) [+IA-8](#2380ia-8identification-and-authentication-non-organizational-users)
IR _1_ | _[IR-6](#2510ir-6incident-reporting)_ | |
MP _1_ | **[MP-2](#2780mp-2media-access)** | |
PE _2_ | _[PE-3](#3830pe-3physical-access-control)_ _[PE-19](#4035pe-19information-leakage)_ |  |
PS _1_ | **[PS-6](#4160ps-6access-agreements)** | |
RA _1_ | _[RA-5](#5220ra-5vulnerability-scanning)_ | |
SA _2_ | _[SA-4](#6020sa-4acquisition-process)_ _[SA-8](#6080sa-8security-engineering-principles)_ |  |  [+SA-22](#6205sa-22unsupported-system-components)
SC _5_ | **[+SC-7](#6260sc-7boundary-protection)** _[+SC-13](#6420sc-13cryptographic-protection)_ _[SC-26](#6536sc-26honeypots)_ **[+SC-28](#6540sc-28protection-of-information-at-rest)** **[SC-101](#6565sc-101unclassified-telecommunications-systems-in-secure-facilities)** | **[+SC-5](#6240sc-5denial-of-service-protection)** **[SC-7(3)](#6270sc-73boundary-protection--access-points)** **[+SC-7(5)](#6290sc-75boundary-protection--deny-by-default--allow-by-exception)** _[+SC-28(1)](#6550sc-281protection-of-information-at-rest--cryptographic-protection)_ | [+SC-8](#6350sc-8transmission-confidentiality-and-integrity) [+SC-8(1)](#6360sc-81transmission-confidentiality-and-integrity--cryptographic-or-alternate-physical-protection) [+SC-12](#6380sc-12cryptographic-key-establishment-and-management) [+SC-17](#6440sc-17public-key-infrastructure-certificates)
SI _4_ | **[+SI-2](#6580si-2flaw-remediation)** **[SI-3](#6610si-3malicious-code-protection)** **[+SI-4](#6650si-4information-system-monitoring)** _[SI-7](#6780si-7software-firmware-and-information-integrity)_ | |


### P1 Controls
```
140 P1
24 AC-1/2/3/3.7/3.9/3.10/4/4.4/4.12/4.13/4.14/4.15/5/6/6.5/7/8/17/18/18.5/19/19.4/19.100/22
4 AT-1/2/2.2 3
8 AU-1/2/3/4/4.1/6/8/12
8 CA-1 / 2.1 /3/3.2 3.3/3.4/6 7.1 
10 CM-1 2 2.7 3 5 6 7 7.5 8 9 
2 CP-1 9
8 IA-1 2 2.1 3 4 5 5.1 6
2 IR-1 9
3 MA-1 3.2 5.2
9 MP-1 2 3 4 5 5.3 8 8.3 8.4
15 PE-1 2 2.3 2.100 3 4 6 6.2 6.3 6.4 8 16 18 18.1 20
7 PL-1 2 4 7 8 8.1 8.2
9 PS-1 3 3.1 3.2 4 5 6 6.2 7
3 RA-1 2 3
5 SA-1 4.2 4.6 4.7 9
17 SC-1 2 5 7 7.3 7.5 7.9 7.14 8 12.2 12.3 18 23 24 28 43 101
6 SI-1 2 3 4 5 8
```
- 140 P1 list in italic referenced in https://cyber.gc.ca/sites/default/files/cyber/publications/Annex%20B%20CCCS%20MEDIUM%20Cloud%20Profile%20Recommendations.xlsx replaces older 2021 https://cyber.gc.ca/sites/default/files/cyber/publications/itsg33-ann4a-1-eng.pdf (replaces moved https://cyber.gc.ca/sites/default/files/publications/itsg33-ann4a-1-eng.pdf)
- See P1 list italic diff of 77 in https://cyber.gc.ca/sites/default/files/cyber/publications/itsg33-ann4a-1-eng.pdf


```mermaid
graph LR;
    style GCP fill:#44f,stroke:#f66,stroke-width:2px,color:#fff,stroke-dasharray: 5 5
    %% mapped and documented

    PBMM-->AU-1;
    PBMM-->AU-2;
    PBMM-->AU-3;
    PBMM-->AU-4;
    PBMM-->AU-4.1;
    PBMM-->AU-6;
    PBMM-->AU-8;
    PBMM-->AU-12;
    PBMM-->CM-1;
    PBMM-->CM-2;
    PBMM-->CM-3;
    PBMM-->CM-5;
    PBMM-->CM-6;
    PBMM-->CM-7;
    PBMM-->CM-7.5;
    PBMM-->CM-8;
    PBMM-->CM-9;
    PBMM-->CP-1;
    PBMM-->IR-1;
    PBMM-->IR-9;
    PBMM-->MA-1;
    PBMM-->MA-3.3;
    PBMM-->MP-2;
    PBMM-->PE-3;
    PBMM-->PE-19;
    PBMM-->RA-1;
    PBMM-->RA-2;
    PBMM-->RA-3;
    %% subset edit point above

    
    %% mapped but not yet documented
    unmapped-->AC-2.1/5/6.5/6.10/7/19;
    unmapped-->AU-3.2/4/9.4;
    unmapped-->CM-3/4/5/8;
    unmapped-->CP-7;
    unmapped-->IA-4/5.1/5.7/5.13/6/8;
    unmapped-->SA-22;
    unmapped-->SC-5/7.7/8/8.1/12/17;
    
    %% control to sub-service
    AC-2-->bucket-not-public;
    AC-2-->enforce-public-access-prevention;
    AC-2-->restrict-public-IP-access-sql;
    AC-2-->Roles;
    AC-2-->Identity-Federation;
    AC-3-->Roles;
    AC-4-->IDS;
    AC-4-->VFW;
    AC-4-->Asset-Inventory;
    AC-6-->Roles;
    AC-12-->Pre-Signed-URLs;
    AC-17.1-->IAP;
    AC-20.3-->BeyondCorp-CAA;
    AU-2-->Monitoring;
    AU-2-->Identity;
    AU-2-->Password-Policies;
    AU-2-->Audit-and-Investigation;
    AU-2-->Apps-Reports-Accounts;
    AU-2-->Alert-Policy;
    AU-2-->Logs-Explorer;
    AU-2-->Logs-Router;
    AU-2-->bucket-not-public;
    AU-2-->bucket-protection-retention-1-sec;
    AU-3-->Monitoring;
    AU-3-->Alert-Policy;
    AU-3-->Logs-Explorer;
    AU-3-->Logs-Router;
    AU-6-->bucket-protection-retention-1-sec;
    AU-6-->Monitoring;
    AU-6-->Alert-Policy;
    AU-6-->Logs-Explorer;
    AU-6-->Logs-Router;
    AU-13-->DLP;
    AU-13-->bucket-not-public;
    AU-13-->Monitoring;
    AU-13-->Alert-Policy;
    AU-13-->Logs-Explorer;
    AU-13-->Logs-Router;
    AU-8-->Event-Logging;
    
    %% post-Terraform
    post-TF-console-->SC-7-->Location-Restriction;
    
    %% requires Traffic Generation app
    AU-12== traffic gen ==>VPC-Flow-Logs;
    AU-12== traffic gen ==>SCC-Findings;
    AU-12-->SCC-Compliance;
    
    AU-9-->Non-Public-->Cloud-Storage;
    AU-9-->Protection-Retention-->Cloud-Storage;
    AT-3-->Certification-Training;
    CA-3-->IAP;
    CA-3-->Cloud-Deploy;
    CA-3-->Deployment-Manager;
    CA-3-->Private-Access;
    CM-2-->Marketplace-Role-restriction;
    IA-2-->Identity-Federation;
    IA-2-->IAP;
    IA-2.1-->Roles;
    IA-2.1-->Identity-Federation;
    IA-2.2-->Identity-Federation;
    IA-2.1-->IAP;
    IA-2.1-->Roles;
    IA-2.2-->Roles;
    IA-5-->IAP;
    IA-5-->Roles;
    IA-5-->2FA;
    IR-6-->Alert-Policy;
    IR-6-->Logs-Explorer;
    IR-6-->Logs-Router;
    IR-6-->bucket-not-public;
    IR-6-->bucket-protection-retention-1-sec
    MP-2-->DLP;
    MP-2-->Data-Center-Security;
    PE-3-->Data-Center-Security;
    PE-19-->Data-Center-Security;
    
    
    RA-5-->SCC-Vulnerabilities;
    RA-5-->Vulnerability-Scanning;
    SA-4-->SCC-Vulnerabilities;
    SA-4-->Vulnerability-Scanning;
    SA-8-->Encryption-at-rest;
    SA-8-->Encryption-in-transit;
    SC-7-->Resource-Location-Restriction;
    SC-7== traffic gen ==>VPC-Firewall-Logs;
    SC-7-->IDS;
    SC-7== traffic gen ==>VPC-Firewall-Rules;
    SC-7.3== traffic gen ==>VPC-Firewall-Logs;
    SC-7.5== traffic gen ==>VPC-Firewall-Logs;
    
    SC-8-->Encryption-at-rest;
    SC-8-->Encryption-in-transit;
    SC-13-->Encryption-at-rest;
    SC-13-->Encryption-in-transit;
    SC-13-->bucket-not-public;
    SC-13-->bucket-protection-retention-1-sec
    SC-26-->SCC-Container-Threat-Detection;
    SC-26-->Armor;
    SC-28.1-->Encryption-at-rest;
    SC-28-->Encryption-at-rest;
    SC-101-->Data-Center-Security;
    SI-2-->Armor;
    SI-3-->Vulnerability-Scanning;
    SI-3-->SCC-Vulnerabilities;
    SI-4== traffic gen ==>Compute-VM;
    SI-4-->Armor;
    SI-4-->VM-logging-agent-logs;
    
    %% sub-service to service
    

    
    2FA-->Identity;
    Alert-Policy-->Cloud-Logging;
    Apps-Reports-Accounts-->Reporting;
    Reporting-->Identity;
    Asset-Inventory-->IAM;
    Armor-->Network-Security;
    Audit-and-Investigation-->Identity;
    bucket-not-public-->Org-Policies;
    bucket-protection-retention-1-sec-->Org-Policies;
    enforce-public-access-prevention-->Org-Policies;
    restrict-public-IP-access-sql-->Org-Policies;
    BeyondCorp-CAA-->Security;
    Certification-Training-->Training;
    Cloud-Identity-->Google-Admin;
    Compute-VM-->Cloud-Logging;
    Data-Center-Security-->Security;
    Cloud-Deploy-->GCP;
    Deployment-Manager-->GCP;
    DLP-->Security;
    Encryption-in-transit-->Security;
    Encryption-at-rest-->Security;
    Event-Logging-->Cloud-Operations-Suite;
    IAP-->Security;
    Identity-Federation-->IAM;
    IDS-->Network-Security;
    Location-Restriction-->Org-Policies;
    Logs-Explorer-->Cloud-Logging;
    Logs-Router-->Cloud-Logging;
    Marketplace-Role-restriction-->Marketplace
    MFA-->Cloud-Identity;
    Monitoring-->GCP;
    Org-Policies-->IAM;
    Password-Policies-->Identity;
    Pre-Signed-URLs-->Cloud-Storage;
    Private-Access-->VPC-Networks;
    Resource-Location-Restriction-->Org-Policies;
    Roles-->IAM;
    SCC-Findings-->SCC;
    SCC-Compliance-->SCC;
    SCC-Container-Threat-Detection-->SCC;
    SCC-Vulnerabilities-->SCC;
    VM-logging-agent-logs-->Cloud-Logging;
    VFW-->VPC-Networks;
    VPC-Flow-Logs-->VPC-Networks;
    VPC-Firewall-Rules-->VPC-Networks;
    VPC-Firewall-Logs-->VPC-Networks;
    Vulnerability-Scanning-->Artifact-Registry;
    
    
    %% service to gcp
    Artifact-Registry-->GCP;
    Cloud-Operations-Suite-->GCP;
    Cloud-Logging-->GCP;
    Cloud-Storage-->GCP;

    Identity-->Admin;
    IAM-->GCP;
    Marketplace-->GCP;
    Network-Security-->GCP;
    SCC-->GCP;
    Security-->GCP;
    Training-->GCP;
    VPC-Networks-->GCP{GCP};

   %%PBHH
    PBHH-->AU-3.2
    PBHH-->IA-2.2
    
```

[mermaid - diagrams as code](https://mermaid-js.github.io/mermaid/#/flowchart?id=graph)


## Security Controls List
Rev: 20231114

- ITSG 33 : Security Control Catalogue : https://www.cyber.gc.ca/en/guidance/annex-3a-security-control-catalogue-itsg-33

- AU-1 - family: audit and accountability - class: technical - AU-1 : [audit and accountability policy and procedures](https://www.cyber.gc.ca/en/guidance/annex-3a-security-control-catalogue-itsg-33#:~:text=AU%2D1%20AUDIT%20AND%20ACCOUNTABILITY%20POLICY%20AND%20PROCEDURES)
- AU-2 - family: audit and accountability - class: technical - AU-2 : [auditable events](https://www.cyber.gc.ca/en/guidance/annex-3a-security-control-catalogue-itsg-33#:~:text=AU%2D2%20AUDITABLE%20EVENTS)
- AU-3 - family: audit and accountability - class: technical - AU-3 : [content of audit records](https://www.cyber.gc.ca/en/guidance/annex-3a-security-control-catalogue-itsg-33#:~:text=AU%2D3%20CONTENT%20OF%20AUDIT%20RECORDS)
- AU-4  - family: audit and accountability - class: technical - AU-4 : [audit storage capacity](https://www.cyber.gc.ca/en/guidance/annex-3a-security-control-catalogue-itsg-33#:~:text=AU%2D4%20AUDIT%20STORAGE%20CAPACITY)
- AU-4(1)  - family: audit and accountability - class: technical - AU-4.1 :  [audit storage capacity | transfer to alternate storage](https://www.cyber.gc.ca/en/guidance/annex-3a-security-control-catalogue-itsg-33#:~:text=AUDIT%20STORAGE%20CAPACITY%20%7C%20TRANSFER%20TO%20ALTERNATE%20STORAGE)
- AU-6  - family: audit and accountability - class: technical - AU-6 : [audit review, analysis, and reporting](https://www.cyber.gc.ca/en/guidance/annex-3a-security-control-catalogue-itsg-33#:~:text=AU%2D6%20AUDIT%20REVIEW%2C%20ANALYSIS%2C%20AND%20REPORTING)
- AU-8  - family: audit and accountability - class: technical - AU-8 : [time stamps](https://www.cyber.gc.ca/en/guidance/annex-3a-security-control-catalogue-itsg-33#:~:text=None.-,AU%2D8%20TIME%20STAMPS,-Control%3A)
- AU-12  - family: audit and accountability - class: technical - AU-12 : [audit generation](https://www.cyber.gc.ca/en/guidance/annex-3a-security-control-catalogue-itsg-33#:~:text=AU%2D9%20PROTECTION%20OF%20AUDIT%20INFORMATION)
- CM-1 - family: configuration management - class: operational - CM-1: [configuration management policy and procedures](https://www.cyber.gc.ca/en/guidance/annex-3a-security-control-catalogue-itsg-33#:~:text=CM%2D1%20CONFIGURATION%20MANAGEMENT%20POLICY%20AND%20PROCEDURES)
- CM-2 - family: configuration management - class: operational - CM-2: [baseline configuration](https://www.cyber.gc.ca/en/guidance/annex-3a-security-control-catalogue-itsg-33#:~:text=CM%2D2%20BASELINE%20CONFIGURATION)
- CM-3 - family: configuration management - class: operational - CM-3: [configuration change control](https://www.cyber.gc.ca/en/guidance/annex-3a-security-control-catalogue-itsg-33#:~:text=CM%2D3%20CONFIGURATION%20CHANGE%20CONTROL)
- CM-5 - family: configuration management - class: operational - CM-5: [access restrictions for change](https://www.cyber.gc.ca/en/guidance/annex-3a-security-control-catalogue-itsg-33#:~:text=CM%2D5%20ACCESS%20RESTRICTIONS%20FOR%20CHANGE)
- CM-6 - family: configuration management - class: operational - CM-6: [configuration settings](https://www.cyber.gc.ca/en/guidance/annex-3a-security-control-catalogue-itsg-33#:~:text=CM%2D6%20CONFIGURATION%20SETTINGS)
- CM-7 - family: configuration management - class: operational - CM-7: [least functionality](https://www.cyber.gc.ca/en/guidance/annex-3a-security-control-catalogue-itsg-33#:~:text=CM%2D7%20LEAST%20FUNCTIONALITY)
- CM-7(5) - family: configuration management - class: operational - CM-7.5: [least functionality | authorized software / whitelisting](https://www.cyber.gc.ca/en/guidance/annex-3a-security-control-catalogue-itsg-33#:~:text=LEAST%20FUNCTIONALITY%20%7C%20UNAUTHORIZED%20SOFTWARE%20/%20BLACKLISTING)
- CM-8 - family: configuration management - class: operational - CM-8: [information system component inventory](https://www.cyber.gc.ca/en/guidance/annex-3a-security-control-catalogue-itsg-33#:~:text=CM%2D8%20INFORMATION%20SYSTEM%20COMPONENT%20INVENTORY)
- CM-9 - family: configuration management - class: operational - CM-9: [configuration management plan](https://www.cyber.gc.ca/en/guidance/annex-3a-security-control-catalogue-itsg-33#:~:text=CM%2D9%20CONFIGURATION%20MANAGEMENT%20PLAN)
- CP-1 - family: contingency planning (continuity planning) - class: operational - CP-1 : [contingency planning policy and procedures](https://www.cyber.gc.ca/en/guidance/annex-3a-security-control-catalogue-itsg-33#:~:text=CP%2D1%20CONTINGENCY%20PLANNING%20POLICY%20AND%20PROCEDURES)
- IR-1 - family: incident response - class: operational - IR-1 [incident response policy and procedures](https://www.cyber.gc.ca/en/guidance/annex-3a-security-control-catalogue-itsg-33#:~:text=IR%2D1%20INCIDENT%20RESPONSE%20POLICY%20AND%20PROCEDURES)
- IR-9 - family: incident response - class: operational - IR-9 :  [information spillage response](https://www.cyber.gc.ca/en/guidance/annex-3a-security-control-catalogue-itsg-33#:~:text=IR%2D9%20INFORMATION%20SPILLAGE%20RESPONSE)
- MA-1 - family: maintenance - class: operational - MA-1 : [system maintenance policy and procedures](https://www.cyber.gc.ca/en/guidance/annex-3a-security-control-catalogue-itsg-33#:~:text=MA%2D1%20SYSTEM%20MAINTENANCE%20POLICY%20AND%20PROCEDURES)
- MA-3(3) - family: maintenance - class: operational - MA-3 : [maintenance tools | prevent unauthorized removal](https://www.cyber.gc.ca/en/guidance/annex-3a-security-control-catalogue-itsg-33#:~:text=MAINTENANCE%20TOOLS%20%7C%20PREVENT%20UNAUTHORIZED%20REMOVAL)
- RA-1 - family: risk assessment - class: management - RA-1 : [risk assessment policy and procedures](https://www.cyber.gc.ca/en/guidance/annex-3a-security-control-catalogue-itsg-33#:~:text=RA%2D1%20RISK%20ASSESSMENT%20POLICY%20AND%20PROCEDURES)
- RA-2 - family: risk assessment - class: management - RA-2 : [security categorization](http://ra-2%20security%20categorization/)
- RA-3 - family: risk assessment - class: management - RA-3 : [risk assessment](https://www.cyber.gc.ca/en/guidance/annex-3a-security-control-catalogue-itsg-33#:~:text=RA%2D3%20RISK%20ASSESSMENT)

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

