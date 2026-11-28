# SOC282 – Phishing Alert: Deceptive Mail Detected

## 1. Lab Overview

This case study documents a phishing alert investigation completed through the LetsDefend course **How to Investigate a SIEM Alert?**

The scenario involves a suspicious email containing a malicious ZIP attachment and a deceptive URL.

| Field | Details |
|---|---|
| Platform | LetsDefend |
| Alert ID | 257 |
| Rule Name | SOC282 - Phishing Alert - Deceptive Mail Detected |
| Severity | Medium |
| Type | Exchange |
| Difficulty | Medium |
| Playbook | Phishing Playbook - Security Analyst |
| Final Result | True Positive |
| Playbook Score | 10 |
| Success Rate | 75% |

## 2. SOC Alert Details

| Field | Details |
|---|---|
| SMTP Address | 103.80.134.63 |
| Device Action | Allowed |
| Email Subject | Free Coffee Voucher |
| Source Address | free@coffeeshooop.com |
| Destination Address | Felix@letsdefend.io |

## 3. Investigation Process

### Step 1 – Parse Email

The email was examined using the information available in the LetsDefend investigation scenario.

**Playbook Answer:** Next

### Step 2 – Identify URLs and Attachments

The email security information showed a hyperlink attached to text inside the email.

**Playbook Answer:** Yes

**Suspicious URL (defanged):**

`hxxps://files-ld.s3.us-east-2.amazonaws[.]com/free-coffee.zip`

### Step 3 – Analyze URL and Attachment

The scenario identified the ZIP attachment as malicious based on threat intelligence analysis.

**File Name:** `Free_coffee.zip`

**Playbook Answer:** Malicious

The course references ANY.RUN and VirusTotal as threat intelligence analysis platforms.

### Step 4 – Check Email Delivery

**Device Action:** Allowed

**Correct Answer:** Delivered

My submitted answer was Not Delivered.

The platform explanation confirmed that the email was allowed and delivered to the recipient.

## 4. Investigation Findings

- A phishing-related alert was generated.
- The email subject was Free Coffee Voucher.
- The email contained a suspicious URL.
- The ZIP attachment was identified as malicious.
- The device action was Allowed.
- The email was delivered to the intended recipient.

## 5. Final Verdict

**True Positive**

The alert was classified as a True Positive in the LetsDefend scenario.

## 6. Playbook Performance

| Investigation Question | Submitted Answer | Result |
|---|---|---|
| Parse Email | Next | As recorded |
| Are there attachments or URLs? | Yes | Correct |
| Analyze URL/Attachment | Malicious | Correct |
| Check if mail delivered? | Not Delivered | Incorrect – Delivered |

**Playbook Score:** 10

**Success Rate:** 75%

### Learning from the Incorrect Answer

The device action is an important field when determining whether an email was delivered or blocked.

An Allowed action indicated that the email was delivered. This was the key detail missed during my investigation.

## 7. MITRE ATT&CK Techniques

The LetsDefend scenario lists these techniques:

- T1566
- T1566.002
- T1059
- T1204

## 8. Key Learning Outcomes

- Understanding phishing-related SIEM alerts.
- Reviewing email sender and recipient information.
- Identifying suspicious URLs and attachments.
- Understanding email delivery status through device actions.
- Learning how threat intelligence platforms support malware analysis.
- Classifying security alerts as True Positive or False Positive.
- Following a structured SOC investigation playbook.

## 9. Evidence

Original LetsDefend screenshots and available investigation evidence are stored in the `evidence/` directory.

## 10. Reference

**Platform:** [LetsDefend](https://app.letsdefend.io/)

**Course:** How to Investigate a SIEM Alert?

**Alert:** SOC282 - Phishing Alert - Deceptive Mail Detected

---

**Author:** Bilal Fairoos

**Focus Areas:** SOC Operations | SIEM | Phishing Investigation | Blue Team

*This is a simulated training exercise completed on LetsDefend. The findings documented here are based on the platform-provided scenario and playbook results, not an independent investigation of a live incident.*
