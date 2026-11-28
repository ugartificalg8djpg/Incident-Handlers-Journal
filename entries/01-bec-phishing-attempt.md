# Entry 01: Business email compromise attempt

**NIST lifecycle phase:** Detection & Analysis

## Description
The accounts payable team at a mid-sized architecture firm flagged an email requesting an urgent change to a vendor's payment routing number. The message impersonated a known supplier and was investigated as a suspected business email compromise (BEC) attempt.

## Tools used
Email header analyser (message trace with SPF, DKIM and DMARC results), domain age lookup (WHOIS).

## The 5 W's
| | |
|---|---|
| **Who** | An external actor spoofing a long-standing HVAC supplier |
| **What** | A look-alike domain, registered nine days earlier with the digit "1" substituted for the letter "l", asked AP to change the supplier's payment details |
| **When** | The email arrived at 8:47 AM and was flagged by the clerk nine minutes later |
| **Where** | The accounts payable inbox on the corporate Microsoft 365 tenant |
| **Why** | To redirect a supplier payment. No payment was released, so nothing beyond the phishing attempt occurred |

## Additional notes
- **Header analysis:** SPF = fail, DKIM = none. Domain registered via a privacy-proxy registrar 9 days prior.
- **Actions taken:** blocked the sender domain at the mail gateway, notified the real supplier out-of-band, added a payment-change verification step (call-back to a known number) to the AP procedure.
- **Open question:** should look-alike domain monitoring be added for the top 20 vendors?

---

[← Back to the journal](../README.md)
