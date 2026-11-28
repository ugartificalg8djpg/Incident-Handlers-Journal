# Entry 02: Ransomware via exposed RDP

**NIST lifecycle phase:** Containment & Recovery

## Description
A file-encrypting ransomware variant was detected on two servers at a regional logistics company after an exposed remote desktop (RDP) port was brute-forced. The case covers containment through recovery.

## Tools used
EDR alert console, firewall and VPN logs, offline backup restore procedure.

## The 5 W's
| | |
|---|---|
| **Who** | An unattributed actor using credential stuffing |
| **What** | After roughly 40 minutes of login attempts, authenticated with a weak local admin password, disabled the endpoint agent and encrypted shared drives on two on-premises Windows servers |
| **When** | Attempts began at 1:31 AM; encryption triggered an EDR alert at 2:14 AM |
| **Where** | An internet-facing RDP endpoint: port 3389 left open on a warehouse management server |
| **Why** | The port had been left exposed without MFA or IP allowlisting after a vendor's temporary remote-support setup was never rolled back |

## Additional notes
- **Containment:** isolated both hosts from the network, closed RDP at the perimeter firewall, rotated all local admin credentials.
- **Recovery:** restored affected shares from the previous night's offline backup (4-hour data loss window). No ransom paid.
- **Follow-up:** audit all firewall rules for other temporary vendor-access exceptions; require MFA on any remote administration path.

---

[← Back to the journal](../README.md)
