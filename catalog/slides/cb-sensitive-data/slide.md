---
id: cb-sensitive-data
description: "Working with sensitive data in the cloud: know which rules cover your data, reduce the risk, plan who runs the secure system, and start with your institution before talking with CloudBank"
kind: parameterized
brand: cloudbank
version: "1.0.0"
owner: aaarendt
params:
  local-contact: ""
---

# Description

A general answer to "can I put sensitive data in the cloud?", in three steps:
know what you have, reduce the risk, and plan who runs the secure system. A box
below sends the audience to their department and institution first, then to
CloudBank, and warns that not every CloudBank program allows regulated data.
Place it after `cb-process` and `cb-nairr` and before `cb-getting-help`.

The slide stays general on purpose. Regulation names and program rules are in
the speaker notes.

## Pending

**Not ready to merge.** Confirm with CloudBank:

- That it can "partner and consult" on sensitive data, including for NAIRR users.
- That the difference between the NAIRR and ACCESS guidance below is
  intentional and current.

## Parameters

- `local-contact` (optional): One line in the bottom box naming the office to
  contact at the host institution, for example
  `"Here: the research compliance office, compliance.example.edu"`. Check it before the
  talk. Default: `""` (hidden when empty).

## Tags

cloudbank, sensitive-data, regulated-data, hipaa, nih, genomic, cui, export-control, ferpa, irb, compliance, security

## Sources

Checked on 2026-12-03. Re-check when the slide is revised.

- NAIRR request guidance (no regulated data in CloudBank accounts):
  https://www.cloudbank.org/best-practices-nairr-cloud-resource-requests
- ACCESS exchange guidance (declare sensitive data, explicit approval,
  Sherlock partnership): https://www.cloudbank.org/best-practices-access-cloud-resource-exchanges
- CloudBank Acceptable Use Policy v4.0: https://www.cloudbank.org/aup
- HHS, de-identification under HIPAA:
  https://www.hhs.gov/hipaa/for-professionals/special-topics/de-identification/index.html
- NIH genomic data security update:
  https://nexus.od.nih.gov/all/2024/09/23/updates-to-data-management-and-access-practices-under-the-nih-genomic-data-sharing-policy

Bump `version` whenever the wording changes.

## Usage

```markdown
---
id: sensitive-data
use: catalog/cb-sensitive-data
params:
  local-contact: "Here: the research compliance office, compliance.example.edu"
---
```

To customise beyond `local-contact`, eject it and edit the HTML directly.

```bash
python3 tools/resolve-catalog.py eject . sensitive-data --catalog=<plugin>/catalog
```
