<div align="center">

# Veridian Logistics: Network & Access Audit

**Checking how the network, guest Wi-Fi and supplier VPN were set up across six distribution centres of a fictional UK logistics company, using the OSI model and NIST CSF**

![Framework](https://img.shields.io/badge/Framework-NIST_CSF-A22846?style=for-the-badge&logo=springsecurity&logoColor=white)
![Review](https://img.shields.io/badge/Review-Network_Segmentation-1E90FF?style=for-the-badge&logo=cisco&logoColor=white)
![Model](https://img.shields.io/badge/Model-OSI_Layers_2--7-E34F26?style=for-the-badge)
![Risk](https://img.shields.io/badge/Risk-Third--Party_Access-6A5ACD?style=for-the-badge)
![Audit](https://img.shields.io/badge/Audit-Independent-1F3A5F?style=for-the-badge)

---

</div>

## The Scenario

Veridian Logistics is a fictional UK logistics company with **950 employees** and **six distribution centres**. Over 18 months it added two new sites and rolled out IoT warehouse tracking (RFID scanners and smart shelving sensors), with each site's network configured ad hoc by local IT. A third-party inventory software vendor was given persistent VPN access for real-time syncing.

The audit was commissioned after a minor incident in which **a guest device on warehouse Wi-Fi reached an internal inventory server.**

---

## Scope and Approach

- Assessed security controls against the five **NIST CSF** functions (Identify, Protect, Detect, Respond, Recover)
- Ran a network segmentation review across all six sites using the **OSI model**:
  - **Layer 2:** VLAN configuration for IoT devices, warehouse Wi-Fi and corporate endpoints
  - **Layer 3:** routing and subnet isolation between guest, IoT and core business networks
  - **Layers 4 to 7:** firewall rules and application-layer access for the third-party VPN
- Reviewed network diagrams, interviewed local IT leads at three sites and tested connectivity between segments
- Reviewed vendor VPN access logs and contract terms for access scope

---

## Key Findings

| Layer | Finding |
|---|---|
| **Layer 2** | Three of six sites had IoT devices and guest Wi-Fi on the same VLAN as corporate workstations, so a compromised IoT device could reach core systems |
| **Layer 3** | The two newest distribution centres had no subnet-level routing restrictions; warehouse sensor broadcast traffic was visible across the whole site network |
| **Layer 4** | The vendor's VPN reached the full warehouse subnet rather than only the inventory application server |
| **Respond** | No incident response runbook covered IoT device compromise |

### NIST CSF Assessment

| Function | Control | Status |
|---|---|---|
| Identify | Asset inventories | ✅ Strong |
| Protect | Network segmentation (VLANs, subnets) | ⚠️ Inconsistent |
| Protect | Third-party VPN access scope | ❌ Over-permissioned |
| Detect | Monitoring on IoT segments | ❌ Absent |
| Respond | IoT compromise runbook | ❌ Absent |

---

## Recommendations

| Priority | Recommendation |
|---|---|
| **HIGH · Layer 2** | Standardise VLAN segmentation at every site: separate VLANs for corporate, guest Wi-Fi and IoT/warehouse devices |
| **HIGH · Layer 4** | Restrict vendor VPN access to the specific host and port combinations the inventory application needs |
| **HIGH · Layer 3** | Apply subnet-level access control lists to restrict inter-VLAN traffic and isolate IoT broadcast domains |
| **MEDIUM · Detect** | Deploy network monitoring and anomaly detection on IoT segments |
| **MEDIUM · Respond** | Add IoT-specific compromise scenarios and containment steps to the incident response plan |

## Outcome

Findings were presented to the IT Director and Operations leadership. A phased remediation plan was approved: VLAN re-segmentation of the two highest-risk sites within one quarter, with vendor access restrictions implemented immediately as a quick win.

---

## How This Relates to IT Support

It uses the networking a support role touches: VLANs, subnets, guest Wi-Fi and VPN access. It also involved talking to local IT leads, testing connections between networks and turning the results into fixes people could act on.

---

## Skills Demonstrated

![Skill](https://img.shields.io/badge/NIST_CSF-informational?style=flat-square)
![Skill](https://img.shields.io/badge/Network_Segmentation-informational?style=flat-square)
![Skill](https://img.shields.io/badge/OSI_Model-informational?style=flat-square)
![Skill](https://img.shields.io/badge/VLAN_%26_ACL_Review-informational?style=flat-square)
![Skill](https://img.shields.io/badge/Third--Party_Risk-informational?style=flat-square)
![Skill](https://img.shields.io/badge/IoT_Security-informational?style=flat-square)
![Skill](https://img.shields.io/badge/Audit_Reporting-informational?style=flat-square)

---

## The Report

| Cover | Background & scope | Findings & outcome |
|---|---|---|
| ![Cover](report/01-cover.png) | ![Background and scope](report/02-background-scope.png) | ![Findings and outcome](report/03-findings-recommendations.png) |

---

<div align="center">

Part of my portfolio: **[ugartificalg8djpg.github.io](https://ugartificalg8djpg.github.io/)**

</div>
