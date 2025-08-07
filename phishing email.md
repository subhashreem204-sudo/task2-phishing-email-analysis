# 📧 Task 2 - Phishing Email Analysis

## 🎯 Objective

To analyze a suspicious phishing email and identify key indicators of phishing such as spoofed sender, suspicious links, and misleading content. This task helps build foundational skills in email threat detection and header analysis.

---

## 📄 Email Source

The phishing email analyzed is a publicly available sample mimicking a PayPal alert.

File included: `email.txt`

Sample content (truncated):

From: security@paypa1.com
Subject: Urgent: Confirm Your Account Information
Dear User,
Your account has been temporarily suspended. Please click the link below to confirm your account details and restore full access.
http://secure-paypa1.com/login


---

## 🕵️‍♀️ Phishing Indicators Identified

| Indicator                  | Description |
|---------------------------|-------------|
| **Fake Sender Email**     | Sent from `security@paypa1.com` (spoofed domain: note the “1” instead of “l”) |
| **Urgent Language**       | Phrases like “Urgent”, “Your account has been suspended” |
| **Suspicious Link**       | The link text appears normal but points to `secure-paypa1.com` |
| **Generic Greeting**      | Uses “Dear User” instead of the recipient’s actual name |
| **Spelling Errors**       | Typo in "recieve" and "verifiction" |
| **Misleading Domain**     | Uses a domain similar to PayPal but is not legitimate |
| **No Digital Signature**  | The email lacked DKIM or SPF validation |

---

## 🛠 Tools Used

- **Email Header Analyzer**: [MXToolbox](https://mxtoolbox.com/EmailHeaders.aspx)
- **Link inspection**: Hover method and manual URL parsing
- **Text inspection**: Manual review for grammar, sender authenticity, and urgency

---

## 🧠 Header Analysis Summary

Email headers revealed:
- Mismatch between `Return-Path` and `From` address
- IP traced to a location inconsistent with PayPal’s mail servers
- No valid DKIM, SPF, or DMARC records (high chance of spoofing)
- Delays in message routing showing abnormal hop behavior

🖼️ Screenshot examples are provided in the `/screenshots` folder:
- `header-results.png`
- `spoofing-detection.png`

---

## 🚨 Why This Is Dangerous

- **Phishing** can lead to stolen credentials or identity theft.
- Malicious links may redirect to fake login portals.
- Spoofed emails can bypass basic spam filters if not configured properly.

---

## ✅ Recommended User Actions

- Do not click suspicious links
- Never enter credentials on unknown websites
- Report such emails to your IT/security team
- Enable two-factor authentication
- Use email providers that enforce SPF/DKIM/DMARC

---

## 📁 Repo Contents



# Myntra mail
MessageId 	0.1.F1.222.1DC0219259CF310.0@m103-181206.aptmail.in
From: 	Myntra <updates@myntra.com> Using NetcoreCloud Mailer
To: 	subhashreem420@gmail.com
Subject: 	Right To Fashion Sale is LIVE 🇮🇳🥳
SPF: 	pass with IP 175.158.66.254
DKIM: 	pass with domain myntra.com
pass with domain ncm14.com
DMARC: 	pass


# CIBIL Mail

MessageId 	D2.16.57406.C4D70986@i-084eae0c069232be8.mta1vrest.sd.prd.sparkpost
From: 	CIBIL <no_reply@knowcibil.transunion.com>
To: 	SUBHASHREEM420@gmail.com
Subject: 	Suppandi learns about CIBIL Score
SPF: 	pass with IP 156.70.53.208
DKIM: 	pass with domain knowcibil.transunion.com
DMARC: 	pass

