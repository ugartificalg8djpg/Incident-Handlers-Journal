# Entry 03: Departing employee data removal

**NIST lifecycle phase:** Post-Incident Activity

## Description
A departing employee at a software company copied a customer contract archive to a personal USB drive three days before their resignation date. The case was reviewed for policy violation and closed out with process recommendations.

## Tools used
DLP (data loss prevention) alert log, endpoint USB device history, HR offboarding checklist.

## The 5 W's
| | |
|---|---|
| **Who** | A sales operations employee serving a two-week notice period |
| **What** | A bulk transfer of a shared drive folder of signed customer contracts to an unregistered USB device, which triggered a DLP rule |
| **When** | 4:05 PM, three business days before their last day |
| **Where** | A company-issued laptop, on-site |
| **Why** | USB storage was not blocked for the role, and departing-employee monitoring only began on the final offboarding day |

## Additional notes
- **Resolution:** HR and legal were looped in; the employee confirmed and deleted the copy under supervision as a condition of a clean separation.
- **Process gap:** departing-employee monitoring should begin at resignation notice, not on the last working day.
- **Recommendation:** block removable storage by default for roles with access to customer contract data, with exceptions granted case by case.

---

[← Back to the journal](../README.md)
