# Entry 04: Misconfigured cloud storage bucket

**NIST lifecycle phase:** Detection & Analysis

## Description
A misconfigured cloud storage bucket belonging to a health-and-wellness app was found publicly listable by an external security researcher, who reported it through the company's disclosure programme before any confirmed misuse.

## Tools used
Cloud provider access logs, bucket policy and IAM review, responsible-disclosure intake ticket.

## The 5 W's
| | |
|---|---|
| **Who** | No malicious actor was identified; reported by an external researcher |
| **What** | A storage bucket's access policy set to public |
| **When** | During a migration |
| **Where** | The app's cloud storage |
| **Why** | An internal engineering change, caught and reported responsibly before confirmed misuse |

## Additional notes
- **Why this entry matters:** detection and analysis is not only about attackers. Configuration drift during routine engineering work is one of the most common causes of real-world data exposure.
- The journal applies the same 5 W's discipline whether the cause is an adversary, an insider or an honest mistake.

---

[← Back to the journal](../README.md)
