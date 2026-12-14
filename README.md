## 📦 End-to-End Hybrid IAM - From HR to Governance Project    
[![Hybrid IAM](https://img.shields.io/badge/Hybrid_IAM-End--to--End-0A2A5A?style=flat-square)](https://github.com/sanjeev0276/End-to-End-Hybrid-IAM-From-HR-to-Governance)
[![HR to AD](https://img.shields.io/badge/HR_SQL-AD-1A5D1A?style=flat-square)](https://github.com/sanjeev0276/End-to-End-Hybrid-IAM-From-HR-to-Governance)
[![Entra ID](https://img.shields.io/badge/Entra_ID-Hybrid_Identity-0078D4?style=flat-square)](https://github.com/sanjeev0276/End-to-End-Hybrid-IAM-From-HR-to-Governance)
[![Okta](https://img.shields.io/badge/Okta-SSO_MFA-00297A?style=flat-square)](https://github.com/sanjeev0276/End-to-End-Hybrid-IAM-From-HR-to-Governance)
[![SailPoint](https://img.shields.io/badge/SailPoint-Governance-800000?style=flat-square)](https://github.com/sanjeev0276/End-to-End-Hybrid-IAM-From-HR-to-Governance)

**Author:** Sanjeev Shrestha | DFW, TX (Shrestha Technologies)  
**Target Roles:** IAM/IGA Engineer | Identity Engineer | Entra ID • Okta • SailPoint Engineer <br>
**Certification:** Preparing for SC 300 | SailPoint Identity Security Engineer  
**Environment:** Entra ID, Okta, SailPoint IIQ, AD, VMware, Azure, SQL Server | <small><i>Original project. Fictional data. No affiliation.</i></small>
### 🗺️ Overall Architecture Overview 
 ![Architecture_Overview](Overall-Architecture-Diagram-V2.png)
 
### 🧭 Quick Navigation and Status
<a id="lab-execution-status"></a>
| Lab       | Focus Area                 | Status | Jump to Lab  |
|-----------|-------------------------------------------|-----------|---------------------------------------------------------------------------|
| **Lab 1** | 👥 HR-AD-EntraID Foundation |✅ |[**Go to Lab 1 >>**](#lab-1-RBAC-Model)  |
| **Lab 2** | 🔑 Okta-SSO-MFA | ✅ |[**Go to Lab 2 >>**](#lab-2-SAML-SSO-Integration) |
| **Lab 3** | ⚖️ SailPoint-IIQ-IGA-Fundamentals | ✅ |[**Go to Lab 3 >>**](#lab-3-MFA-Policy)  |
| **Lab 4** | ✍️ JML-PowerShell | ✅ |[**Go to Lab 4 >>**](#lab-4-JML-Lifecycle) |
| **Lab 5** | Adaptive MFA, Step-Up & Zero Trust | ✅ | [**Go to Lab 5 >>**](#lab-5-adaptive-mfa-step-up-authentication--zero-trust) |
| **Lab 6** | JML Lifecycle Automation | ✅ | [**Go to Lab 6 >>**](#lab-6-okta-jml-lifecycle-automation) 
---
### 📈 Summary and Business Impact
* **One trusted source for every identity (Lab 1):** HR feed becomes the single truth. No manual accounts, no duplicate identities.
* **Movers get the right access automatically (Lab 1 and Lab 2):** When Ravi moved Finance → IT, he lost Finance access and gained IT access. No leftover access.
* **Leavers lose access fast (Lab 1 and Lab 4):** Contractor was marked Terminated, then all remaining access was revoked and verified gone. No orphan accounts.
* **Fraud risk is caught and fixed (Lab 3):** No one can both create and approve a payment. The violation was found (1), fixed, and re-checked (0).
* **Every recorded access decision is traceable (Lab 4):** Managers reviewed, approved, and revoked access with a full history — who, what, when. Provides traceable evidence of recorded access reviews, approvals, and revocations. 
---
### 🛠️ Key Skills Demonstrated
* Identity Foundation, SailPoint IIQ, Identity Governance, Identity Cube, Aggregation, Correlation 
* RBAC & Entitlements, HR-Source, Delimited File Connector, HR_Feed.csv, Roles
* SoD & Policy Violations, Remediation
* Access Certification & Requests, Joiner-Mover-Leaver (JML)
  
### 🧰 Technologies Used
| Category | Technologies |
|-----------|-------------|
| IGA Platform | SailPoint IdentityIQ (IIQ) |
| Identity Source | HR-Source, Delimited File Connector, HR_Feed.csv |
| Access Model | RBAC, Roles, Entitlements |
| Governance | SoD Policy, Access Certification |
| Lifecycle | Joiner-Mover-Leaver (JML) |

### 🔍 Lab Details and Visual Proof
<a id="lab-1-RBAC-Model"></a>
#### Lab 1: HR-AD-EntraID Foundation
**Key Learnings and Takeaways:**
* HR is the start. HR has the true list. HR says joined, moved, or left. Everyone follows HR.
* AD is the middle. PowerShell made users in one go. No clicking one by one. AD holds users, groups, and passwords.
* Entra Connect is the bridge. It copied AD users to Entra ID automatically.Changes in AD show up in Entra ID.
  <br><br>
<small>📌 ***NOTE:*** My [AD-Entra ID Integration Project](https://github.com/sanjeev0276/IAM-AD-EntraID-Integration/blob/main/README.md) (Lab 5) goes into detail on AD-Entra ID Integration.</small>
<details>
<summary>🖼️ <b>Click Here to View Lab 1 Diagrams and Screenshots ➡️</b></summary>
<br>
 
 #### Architecture Diagram
![Architecture_Diagram](Lab01-HR-AD-Entra%20ID-Foundation/Screenshots/Architecture-Diagram.png)
* **HR-Sql:**  
  ![HR-Sql](Lab01-HR-AD-Entra%20ID-Foundation/Screenshots/HR-Sql.png)
* **AD-Users-Asha:**  
  ![AD-Users](Lab01-HR-AD-Entra%20ID-Foundation/Screenshots/AD-Users.png)
* **Entra Connect Sync – Synchronization Service Manager:**  
  ![Entra-Connect-Sync](Lab01-HR-AD-Entra%20ID-Foundation/Screenshots/Entra-Connect-Sync.png)
* **Entra-Asha-Detail:**  
  ![Entra-Asha-Detail](Lab01-HR-AD-Entra%20ID-Foundation/Screenshots/Entra-Asha-Detail.png)
  
</details>

### [↑ Back to Lab Execution Status](#lab-execution-status)

<a id="lab-2-SAML-SSO-Integration"></a>
### Lab 2: Okta-SSO-MFA
**Key Learnings and Takeaways:**
* AD is source. Okta is login. AD holds users. Okta checks login.
* MFA stops password theft. Password alone is not enough. Need phone code too.
* SSO is 1 login. many apps Login once in Okta. Open apps without new password.
  
<details>
<summary>🖼️ <b>Click Here to View Lab 2 Diagrams and Screenshots ➡️</b></summary>

<br>

#### Architecture Diagram
![Architecture Diagram](Lab02-Okta-SSO-MFA/Screenshots/Architecture-Diagram.png)

* **Asha-In-Joiners-Group-In-AD:**  
  ![Asha-Joiners-Group-In-AD](Lab02-Okta-SSO-MFA/Screenshots/Asha-Joiners-Group-In-AD.png)
* **Okta-AD-Connection-Successful:**  
  ![Okta-AD-Connection-Successful](Lab02-Okta-SSO-MFA/Screenshots/Okta-AD-Connection-Successful.png)
* **Users-In-Okta-From-AD:**  
  ![Users-In-Okta-From-AD](Lab02-Okta-SSO-MFA/Screenshots/Users-In-Okta-From-AD.png)
* **Groups-In-Okta-From-AD:**  
  ![Groups-In-Okta-From-AD](Lab02-Okta-SSO-MFA/Screenshots/Groups-In-Okta-From-AD.png)
* **MFA-Enrollement-Policy:**  
  ![MFA-Enrollement-Policy](Lab02-Okta-SSO-MFA/Screenshots/MFA-Enrollement-Policy.png)
* **Asha-MFA-Login:**  
  ![Asha-MFA-Login](Lab02-Okta-SSO-MFA/Screenshots/Asha-MFA-Login.png)
* **Asha-MFA-Success-SSO-Assigned:**  
  ![Asha-MFA-Success-SSO-Assigned](Lab02-Okta-SSO-MFA/Screenshots/Asha-MFA-Success-SSO-Assigned.png)
</details>

---
### [↑ Back to Lab Execution Status](#lab-execution-status)
<a id="lab-3-MFA-Policy"></a>
### Lab 3: SailPoint-IIQ-IGA-Fundamentals

**Key Learnings and Takeaways:**
* HR is source. AD is hub.HR → AD → everything else pulls from AD
* SailPoint doesn't create users. It pulls from AD and governs
* Certification, SoD, audit logs, revoke — prove who should still have access

<details>
<summary>🖼️ <b>Click Here to View Lab 3 Diagrams and Screenshots ➡️</b></summary>

<br>

#### Architecture Diagram
![Architecture Diagram](Lab03-SailPoint-IIQ-IGA-Fundamentals/Screenshots/Architecture-Diagram.png)

* **Aggregation-HR-Source:**  
  ![Aggregation-HR-Source](Lab03-SailPoint-IIQ-IGA-Fundamentals/Screenshots/Aggregation-HR-Source.png)
* **Identity-Cubes:**  
  ![Identity-Cubes](Lab03-SailPoint-IIQ-IGA-Fundamentals/Screenshots/Identity-Cubes.png)
* **Roles:**  
  ![Roles](Lab03-SailPoint-IIQ-IGA-Fundamentals/Screenshots/Roles.png)
* **SoD-Policy:**  
  ![SoD-Policy](Lab03-SailPoint-IIQ-IGA-Fundamentals/Screenshots/SoD-Policy.png)
* **Certification-Campaign:**  
  ![Certification-Campaign](Lab03-SailPoint-IIQ-IGA-Fundamentals/Screenshots/Certification-Campaign.png)

</details>

---
### [↑ Back to Lab Execution Status](#lab-execution-status)

<a id="lab-4-JML-Lifecycle"></a>
### Lab 4: JML-PowerShell
**Key Learnings and Takeaways:**
* HR drives everything. One HR change starts the whole flow.
* JML = 3 moves. Joiner creates, Mover updates, Leaver disables.
* AD change syncs forward. Entra ID updates, SailPoint picks it up on next pull.

<details>
<summary>🖼️ <b>Click Here to View Lab 4 Diagrams and Screenshots ➡️</b></summary>

<br>

#### Architecture Diagram
![Architecture Diagram](Lab04-JML-PowerShell/Screenshots/Architecture-Diagram.png)

* **HR-Employees-Before-Details:**  
  ![HR-Employees-Before-Details](Lab04-JML-PowerShell/Screenshots/HR-Employees-Before-Details.png)  

* **HR-Employees-After-Details:**  
 ![HR-Employees-After-Details](Lab04-JML-PowerShell/Screenshots/HR-Employees-After-Details.png)

* **Active-Directory-Before-Details:**  
  ![AD-Before-Details](Lab04-JML-PowerShell/Screenshots/AD-Before-Details.png)  

* **Active-Directory-After-Details:**  
 ![AD-After-Details](Lab04-JML-PowerShell/Screenshots/AD-After-Details.png) 

* **EntraID-Maya-Disabled-Profile:**  
  ![EntraID-Maya-Disabled-Profile](Lab04-JML-PowerShell/Screenshots/EntraID-Maya-Disabled-Profile.png)
  
* **EntraID-Ravi-Finance-Profile:**  
  ![EntraID-Ravi-Finance-Profile](Lab04-JML-PowerShell/Screenshots/EntraID-Ravi-Finance-Profile.png)

* **EntraID-Users-After:**  
  ![EntraID-Users-After](Lab04-JML-PowerShell/Screenshots/EntraID-Users-After.png)

</details>

---
### [↑ Back to Lab Execution Status](#lab-execution-status)

<a id="lab-5-adaptive-mfa-step-up-authentication--zero-trust"></a>
### Lab 5: Adaptive MFA, Step-Up Authentication and Zero Trust
**🔑 Key Learnings and Takeaways:**
* Defined trusted vs. untrusted IP Network Zones. Constructed Adaptive Sign-On Rules to require MFA or block access based on client network context.
* Enforced step-up authentication policies on high-value resources (e.g., SharePoint) to challenge active sessions upon accessing sensitive data.

<details>
<summary>🖼️ <strong>CLICK HERE To View LAB 5 Diagrams And Screenshots ➡️</strong></summary>

<br>

#### Architecture Diagram
![Architecture Diagram](Lab%205%20-%20Okta%20MFA%20and%20Adaptive%20Authentication/Screenshots/Architecture_Diagram.png)

#### MFA & Policy Verification
* **Authenticator Enrollment & Passwordless Setup:**  
  ![Enroll Okta Verify](Lab%205%20-%20Okta%20MFA%20and%20Adaptive%20Authentication/Screenshots/Enroll_Okta_Verify.png)  
  ![Passwordless Enrollment](Lab%205%20-%20Okta%20MFA%20and%20Adaptive%20Authentication/Screenshots/Passwordless_Enrollment_1.png)
* **Network Zones & Adaptive Rules:**  
  ![Network Zones](Lab%205%20-%20Okta%20MFA%20and%20Adaptive%20Authentication/Screenshots/Network_Zones.png)  
  ![Adaptive Policy Outside Network](Lab%205%20-%20Okta%20MFA%20and%20Adaptive%20Authentication/Screenshots/Risk_Based_Adaptive_MFA_Policy_OutsideNetwork.png)  
  ![Adaptive Policy Corporate Network](Lab%205%20-%20Okta%20MFA%20and%20Adaptive%20Authentication/Screenshots/Risk_Based_Adaptive_MFA_Policy_Corporate.png)
* **Step-Up Authentication Engine:**  
  ![Step Up Policy](Lab%205%20-%20Okta%20MFA%20and%20Adaptive%20Authentication/Screenshots/Step_Up_Authentication_Policy.png)  
  ![Step Up Rule](Lab%205%20-%20Okta%20MFA%20and%20Adaptive%20Authentication/Screenshots/Step_Up_Authentication_Rule.png)  
  ![Step Up High Assurance](Lab%205%20-%20Okta%20MFA%20and%20Adaptive%20Authentication/Screenshots/Step_Up_Authentication_High_Assurance_Policy.png)
* **User Authentication Testing:**  
  ![John Smith Access](Lab%205%20-%20Okta%20MFA%20and%20Adaptive%20Authentication/Screenshots/John_Smith_Access.png)  
  ![Jane Doe Access](Lab%205%20-%20Okta%20MFA%20and%20Adaptive%20Authentication/Screenshots/Jane_Doe_Access.png)

</details>

---
### [↑ Back to Lab Execution Status](#lab-execution-status)

<a id="lab-6-okta-jml-lifecycle-automation"></a>
### Lab 6: Okta JML Lifecycle Automation
**🔑 Key Learnings & Takeaways:**
- Automates Joiner, Mover, and Leaver lifecycle actions using PowerShell and Active Directory.
- Uses the Okta AD Agent and Full/Incremental Import to validate applicable AD changes in Okta.
- Supports CSV-driven batch processing for multiple lifecycle actions.
<details>
<summary>🖼️ <strong>CLICK HERE To View LAB 6 Diagrams And Screenshots ➡️</strong></summary>

<br>

#### Architecture Diagram
![Architecture Diagram](Lab%206%20-%20Okta%20JML%20Lifecycle%20Automation/Screenshots/Architecture_Diagram.png)

#### Joiner Mover Leaver Lifecycle
* **Joiner Onboarding Script:**  
  ![Joiner_Onboarding_Script](Lab%206%20-%20Okta%20JML%20Lifecycle%20Automation/Screenshots/Joiner_Onboarding_Script.png)    
* **IT Confirmation:**  
  ![IT_Confirmation](Lab%206%20-%20Okta%20JML%20Lifecycle%20Automation/Screenshots/IT_Confirmation.png)  
* **Mover Script:**  
  ![Mover_Script](Lab%206%20-%20Okta%20JML%20Lifecycle%20Automation/Screenshots/Mover_Script.png)    
* **Finance Confirmation:**  
  ![Finance_Confirmation](Lab%206%20-%20Okta%20JML%20Lifecycle%20Automation/Screenshots/Finance_Confirmation.png)
* **Leaver Script:**  
  ![Leaver_Script](Lab%206%20-%20Okta%20JML%20Lifecycle%20Automation/Screenshots/Leaver_Script.png)
* **Deactivation Confirmation:**  
  ![Deactivation_Confirmation](Lab%206%20-%20Okta%20JML%20Lifecycle%20Automation/Screenshots/Deactivation_Confirmation.png)
* **CSV Driven Batch Processing:**  
  ![CSV_Driven_Batch_Processing](Lab%206%20-%20Okta%20JML%20Lifecycle%20Automation/Screenshots/CSV_Driven_Batch_Processing.png)
* **Activated Deactivated Confirmation:** 
  ![Activated_Deactivated_Confirmation](Lab%206%20-%20Okta%20JML%20Lifecycle%20Automation/Screenshots/Activated_Deactivated_Confirmation.png)
* **HR Group Confirmation:** 
  ![HR_Group_Confirmation](Lab%206%20-%20Okta%20JML%20Lifecycle%20Automation/Screenshots/HR_Group_Confirmation.png)
* **Finance Group Confirmation:** 
  ![Finance_Group_Confirmation](Lab%206%20-%20Okta%20JML%20Lifecycle%20Automation/Screenshots/Finance_Group_Confirmation.png)
</details>

---
### [↑ Back to Lab Execution Status](#lab-execution-status)

### 📊 Project Metrics
Scope: Lab-scale demo with 4 fictional identities - built to demonstrate the full IGA lifecycle, not production scale.
| Metric | Count |
| --- | --- |
| Identities Managed | 4 |
| Roles Created | 2 |
| Entitlements Created | 5+ |
| SoD Policies | 1 |
| Violations Found | 1 |
| Violations Remediated | 1 |
| Certification Campaigns | 1 |
| Access Requests Approved | 1 |

### 🏢 Real-World Enterprise Mapping
| Lab | Enterprise Use Case |
|------|------|
| 👥 Lab 1 | HR Authoritative Source |
| 🔑 Lab 2 | Birthright Access |
| ⚖️ Lab 3 | Compliance Controls |
| ✍️ Lab 4 | Quarterly Access Reviews |

---
**🌐 Connect with me on LinkedIn:** 🔗 www.linkedin.com/in/sanjeev-shrestha-iam

