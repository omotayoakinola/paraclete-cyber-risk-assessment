# Paraclete
## Stage 7: Residual Risk Assessment

**Confidential | Internal Use Only**

## Purpose

This document calculates the residual risk for each of the nineteen identified risks at Paraclete after accounting for the protective value of existing controls assessed in Stage 6. Residual risk represents the level of risk that remains after existing controls are considered. It is calculated by adjusting the inherent risk score from Stage 5 based on the overall control effectiveness rating established in Stage 6.

## Residual Risk Calculation Methodology

| Overall Control Effectiveness | Reduction Applied |
|---|---:|
| High | 75% |
| Moderate | 50% |
| Low | 25% |
| Low to Ineffective | 0% |
| Low to Absent | 0% |
| Ineffective to Absent | 0% |
| Absent to Ineffective | 0% |
| Absent | 0% |

**Formula:**

Residual Risk = Inherent Risk × (1 − Control Effectiveness Reduction Percentage)

**Rounding rule:** Where the calculated residual risk produces a decimal, the score is rounded to the nearest whole number for risk level classification.

**Note on reduction percentages:** The reduction percentages applied in this assessment represent Paraclete's defined risk reduction assumptions for translating control effectiveness into residual risk scores. They are engagement-specific assumptions and are not presented as universally established facts.

**Treatment of mixed effectiveness ratings:** Where an overall control effectiveness rating combines two or more effectiveness levels, the lowest applicable reduction is used. Consequently, ratings that include Ineffective or Absent receive no risk reduction. This conservative approach avoids assigning protective value that the assessment has not established.

## Residual Risk Level

| Score | Level |
|---|---|
| 1–4 | Low |
| 5–9 | Medium |
| 10–14 | High |
| 15–25 | Critical |

---

## Area 1: Identity and Access Management

### Risk 1: Unauthorised Access by Former Staff

**Inherent Risk Score:** 25  
**Overall Control Effectiveness:** Low  
**Residual Risk Calculation:** 25 × (1 − 0.25) = 18.75, rounded to 19  
**Residual Risk Score:** 19  
**Residual Risk Level:** Critical

**Justification:** The offboarding access deprovisioning process provides minimal protection but consistently fails to operate within its documented 24-hour requirement. The remaining controls are ineffective or absent. The residual risk is reduced slightly but remains critical, reflecting the confirmed condition of former staff accounts remaining active after exit and the HR interview finding that notification to IT takes three to five business days against a documented 24-hour requirement.

### Risk 2: Authentication Bypass Through Weak Conditional Access

**Inherent Risk Score:** 20  
**Overall Control Effectiveness:** Low  
**Residual Risk Calculation:** 20 × (1 − 0.25) = 15  
**Residual Risk Score:** 15  
**Residual Risk Level:** Critical

**Justification:** Conditional access policies exist in documentation but are not confirmed as fully operational. They provide only minimal theoretical protection against authentication bypass through weak conditional access configurations. Privileged access management is absent, while periodic access reviews do not directly address authentication security configurations or detect bypass attempts. The residual risk remains critical because the operational effectiveness of the primary protective control cannot be relied upon.

### Risk 3: Privilege Escalation Through Ungoverned Privileged Access

**Inherent Risk Score:** 20  
**Overall Control Effectiveness:** Absent to Ineffective  
**Residual Risk Calculation:** 20 × (1 − 0) = 20  
**Residual Risk Score:** 20  
**Residual Risk Level:** Critical

**Justification:** No formal privileged access management process exists at Paraclete. There is no inventory, review or governance of privileged accounts. Periodic access reviews are infrequent and undocumented, while conditional access policies do not address excessive permissions assigned to already authenticated users. The residual risk equals the inherent risk because the primary control is absent and the remaining controls provide no meaningful protection against privilege escalation.

### Risk 4: Undetected Permission Creep Through Infrequent Access Reviews

**Inherent Risk Score:** 20  
**Overall Control Effectiveness:** Low  
**Residual Risk Calculation:** 20 × (1 − 0.25) = 15  
**Residual Risk Score:** 15  
**Residual Risk Level:** Critical

**Justification:** Periodic access reviews provide minimal detection capability but occur once every eight months against a quarterly requirement and are undocumented. The frequency and lack of formal sign-off limit their effectiveness in identifying permission creep. Privileged access management is absent, while conditional access policies do not address excessive permissions. The residual risk remains critical, reflecting the confirmed gap between required and actual access review frequency.

---

## Area 2: Customer Data Handling

### Risk 5: Unprotected Customer Data Due to Absent Data Classification

**Inherent Risk Score:** 25  
**Overall Control Effectiveness:** Low to Ineffective  
**Residual Risk Calculation:** 25 × (1 − 0) = 25  
**Residual Risk Score:** 25  
**Residual Risk Level:** Critical

**Justification:** The foundational data classification policy is absent. Although access restrictions and some encryption capability exist within Azure infrastructure, they provide only limited protection without documented classification and encryption requirements. The Acceptable Use Policy is also unenforced. The mixed control effectiveness rating includes ineffective protection, so no risk reduction is applied. Residual risk therefore remains at the inherent level.

### Risk 6: Customer Data Exposure Through Policy Violations

**Inherent Risk Score:** 25  
**Overall Control Effectiveness:** Ineffective to Absent  
**Residual Risk Calculation:** 25 × (1 − 0) = 25  
**Residual Risk Score:** 25  
**Residual Risk Level:** Critical

**Justification:** The Acceptable Use Policy is unenforced, and active violations are already confirmed through the Senior Product Operations Manager interview, including WhatsApp use for customer data communications and personal OneDrive storage for dispute records. Data classification and management reinforcement controls are absent. Existing controls provide no meaningful protection against this risk, so residual risk equals inherent risk.

### Risk 7: Unauthorized Access to Customer Data Through Expanded Permissions

**Inherent Risk Score:** 25  
**Overall Control Effectiveness:** Low  
**Residual Risk Calculation:** 25 × (1 − 0.25) = 18.75, rounded to 19  
**Residual Risk Score:** 19  
**Residual Risk Level:** Critical

**Justification:** Access restrictions provide minimal protection but have already proven insufficient to maintain intended permission boundaries. Periodic access reviews are too infrequent to detect unauthorized permission expansion in a timely manner, while data classification is absent. The residual risk is reduced slightly but remains critical because the existing access restrictions have not prevented the confirmed expansion of permissions.

### Risk 8: Customer Data Interception Through Inadequate Encryption

**Inherent Risk Score:** 15  
**Overall Control Effectiveness:** Low  
**Residual Risk Calculation:** 15 × (1 − 0.25) = 11.25, rounded to 11  
**Residual Risk Score:** 11  
**Residual Risk Level:** High

**Justification:** Some encryption capability exists within Azure infrastructure and provides minimal protection. However, no documented encryption standard has been defined or applied systematically. The absence of data classification also limits the organization's ability to prioritize encryption protections according to data sensitivity. The residual risk reduces from critical to high, reflecting the limited protection provided by existing encryption capability.

### Risk 9: Regulatory Sanction Due to Absent Breach Notification Procedure

**Inherent Risk Score:** 20  
**Overall Control Effectiveness:** Absent  
**Residual Risk Calculation:** 20 × (1 − 0) = 20  
**Residual Risk Score:** 20  
**Residual Risk Level:** Critical

**Justification:** The breach notification procedure and data classification policy are both absent. The existing remediation tracker addresses CBN examination findings but does not provide operational protection against failure to identify, assess, escalate and notify reportable personal data breaches. No meaningful protective control exists for this risk. Residual risk therefore equals inherent risk.

---

## Area 3: Cybersecurity Awareness and Human Risk

### Risk 10: Staff Susceptibility to Phishing and Social Engineering

**Inherent Risk Score:** 20  
**Overall Control Effectiveness:** Low  
**Residual Risk Calculation:** 20 × (1 − 0.25) = 15  
**Residual Risk Score:** 15  
**Residual Risk Level:** Critical

**Justification:** Annual cybersecurity awareness training provides minimal protection against phishing and social engineering. However, knowledge retention is unverified, and training occurs only once per year without reinforcement. Formal knowledge assessment, phishing simulation and continuous awareness communications are absent. The residual risk remains critical because the existing training provides only limited protection and staff susceptibility is not being systematically tested.

### Risk 11: Unverified Security Behavior Due to Absent Knowledge Assessment

**Inherent Risk Score:** 15  
**Overall Control Effectiveness:** Low to Absent  
**Residual Risk Calculation:** 15 × (1 − 0) = 15  
**Residual Risk Score:** 15  
**Residual Risk Level:** Critical

**Justification:** The primary control needed to address this risk, formal knowledge assessment, is absent. Although annual cybersecurity awareness training provides a minimal foundation for security behavior, its effectiveness cannot be verified or demonstrated without assessment. The mixed control effectiveness rating includes an absent primary control, so no risk reduction is applied. Residual risk remains critical.

### Risk 12: Undetected Phishing Susceptibility Across Staff

**Inherent Risk Score:** 20  
**Overall Control Effectiveness:** Low to Absent  
**Residual Risk Calculation:** 20 × (1 − 0) = 20  
**Residual Risk Score:** 20  
**Residual Risk Level:** Critical

**Justification:** The primary control needed to detect and measure staff phishing susceptibility, a phishing simulation programme, is absent. Annual training provides only a minimal foundation and cannot substitute for exercises that test actual staff behavior under realistic phishing conditions. Formal knowledge assessment is also absent. No risk reduction is applied because the overall control effectiveness rating includes absent controls.

### Risk 13: Fraudulent Access Through Undetected Credential Sharing

**Inherent Risk Score:** 25  
**Overall Control Effectiveness:** Ineffective to Absent  
**Residual Risk Calculation:** 25 × (1 − 0) = 25  
**Residual Risk Score:** 25  
**Residual Risk Level:** Critical

**Justification:** No regular audit log monitoring and review process exists to identify suspicious account activity or potential credential sharing. The Acceptable Use Policy prohibits credential sharing but is unenforced, while management reinforcement is absent. Active credential sharing has already been confirmed through the Senior Product Operations Manager interview. Existing controls provide no meaningful protection, so residual risk equals inherent risk.

### Risk 14: Security Behavior Degradation Between Training Cycles

**Inherent Risk Score:** 15  
**Overall Control Effectiveness:** Low to Absent  
**Residual Risk Calculation:** 15 × (1 − 0) = 15  
**Residual Risk Score:** 15  
**Residual Risk Level:** Critical

**Justification:** Annual training provides a minimal foundation for security awareness, but continuous security awareness communications and management reinforcement are absent. Behavioral degradation between training cycles is already supported by the policy violations identified during stakeholder interviews. The mixed control effectiveness rating includes absent supporting controls, so no risk reduction is applied. Residual risk remains critical.

### Risk 15: Normalised Policy Violations Through Absent Management Accountability

**Inherent Risk Score:** 20  
**Overall Control Effectiveness:** Ineffective to Absent  
**Residual Risk Calculation:** 20 × (1 − 0) = 20  
**Residual Risk Score:** 20  
**Residual Risk Level:** Critical

**Justification:** Management accountability for security behavior enforcement is absent, while the Acceptable Use Policy is unenforced. Active policy violations are already normalised across the operations team, as confirmed through the Senior Product Operations Manager interview. Continuous awareness communications are also absent. Existing controls provide no meaningful protection against this risk, so residual risk equals inherent risk.

---

## Area 4: Governance and Policy Posture

### Risk 16: Regulatory Non-Compliance Due to Outdated or Absent Policies

**Inherent Risk Score:** 20  
**Overall Control Effectiveness:** Low  
**Residual Risk Calculation:** 20 × (1 − 0.25) = 15  
**Residual Risk Score:** 15  
**Residual Risk Level:** Critical

**Justification:** The policy review cycle provides minimal governance oversight but operates below the standard required to maintain regulatory compliance. The policy approval governance control is absent, and two key policies are either absent or inactive. The remediation tracker provides some limited oversight, but two of three findings have exceeded their deadlines. The residual risk remains critical because the existing governance controls provide only minimal protection.

### Risk 17: Escalated Regulatory Findings Due to Overdue Remediation

**Inherent Risk Score:** 20  
**Overall Control Effectiveness:** Low  
**Residual Risk Calculation:** 20 × (1 − 0.25) = 15  
**Residual Risk Score:** 15  
**Residual Risk Level:** Critical

**Justification:** The remediation tracker provides minimal visibility into open CBN examination findings but is not driving timely remediation action. Two of three findings have already exceeded their target remediation deadlines. The policy review control does not specifically address tracking and closure of regulatory findings. The residual risk remains critical, reflecting the confirmed overdue status of regulatory commitments.

### Risk 18: Supply Chain Attack Through Unassessed Third Party Vendors

**Inherent Risk Score:** 20  
**Overall Control Effectiveness:** Absent to Ineffective  
**Residual Risk Calculation:** 20 × (1 − 0) = 20  
**Residual Risk Score:** 20  
**Residual Risk Level:** Critical

**Justification:** Third party risk management is absent in operational form. Although the Third Party Risk Management Policy exists in draft form, no vendor risk assessments have been conducted. The Acceptable Use Policy is unenforced against unapproved tool use, and policy approval governance is absent. An unapproved vendor is already confirmed as processing customer reference data without a security assessment or data processing agreement. No risk reduction is applied because the primary control is absent and supporting controls are ineffective or absent.

### Risk 19: Governance Failure Due to Absent Policy Approval Process

**Inherent Risk Score:** 20  
**Overall Control Effectiveness:** Low to Absent  
**Residual Risk Calculation:** 20 × (1 − 0) = 20  
**Residual Risk Score:** 20  
**Residual Risk Level:** Critical

**Justification:** The primary control needed to address this risk, a formal policy approval timeline and escalation process, is absent. The policy review cycle provides minimal governance oversight but does not ensure that drafted policies move through approval within defined timeframes. The remediation tracker does not address stalled policy approvals. The mixed control effectiveness rating includes an absent primary control, so no risk reduction is applied. Residual risk remains critical, reflecting the confirmed six-month delay in approving the draft data classification framework.

---

## Stage 7 Summary

| Residual Risk Level | Number of Risks | Percentage |
|---|---:|---:|
| Critical (15–25) | 18 | 95% |
| High (10–14) | 1 | 5% |
| Medium (5–9) | 0 | 0% |
| Low (1–4) | 0 | 0% |
| **Total** | **19** | **100%** |

Eighteen of the nineteen identified risks remain at critical residual risk level after accounting for the protective value of existing controls. Only one risk, Risk 8, Customer Data Interception Through Inadequate Encryption, reduces from critical to high. This reduction reflects the limited encryption capability that exists within Paraclete's Azure infrastructure.

No risks reduce to medium or low. The result demonstrates that existing controls provide insufficient protection across all four scope areas.

Eight risks receive a 25% reduction because their overall control effectiveness is rated Low. These are Risks 1, 2, 4, 7, 8, 10, 16 and 17. The remaining eleven risks receive zero reduction because their overall control effectiveness ratings are mixed or include Ineffective or Absent controls. This conservative treatment avoids assigning a reduction where the assessment has not established sufficient protective value.

This residual risk profile represents Paraclete's current exposure before remediation. It establishes the baseline from which the organization must prioritize and implement the treatment actions defined in Stage 8. The current risk position is not presented as acceptable. The target residual risk after implementation of the treatment plans will provide the basis for measuring progress against Paraclete's risk appetite.
