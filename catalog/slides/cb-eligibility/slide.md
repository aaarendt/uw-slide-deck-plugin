---
id: cb-eligibility
description: "CloudBank eligibility: who can lead a project, no external grant needed, and no cost to the researcher"
kind: verbatim
brand: cloudbank
version: "2.0.0"
owner: aaarendt
---

# Description

Who can apply for CloudBank access, and that it costs the researcher nothing.
A shaded strip states the two entry criteria (who and what). Two short points
follow: no external grant is needed to apply, and graduate students can lead
Explore or Discover projects with their advisor as co-PI. A navy band at the
bottom says "Cloud computing at no cost to you" and that NSF sponsors access
through ACCESS and the NAIRR Pilot. Sources are linked in the footer line.

Which workloads CloudBank is meant for is on `cb-recommended-uses`; place that
slide right after this one. Version 1.0.0 of this slide showed both.

The on-slide text is condensed to fit the 1.5rem minimum font size. The
speaker notes quote the ACCESS eligibility rule word for word and add what to
say about funding limits.

## Tags

cloudbank, eligibility, access, allocations, cost, program

## Sources

Version 1.0.0 was accepted by the slide owner on 2026-11-02. This version was
re-checked against the pages below on 2026-12-03. CloudBank's program details
change: re-check the slide when they do, and bump `version` if the wording
changes. Approval of the 2.0.0 wording is not recorded here yet.

- ACCESS allocations policy (who can lead a project; graduate students lead Explore or Discover projects with their advisor as co-PI, in the appendix on further details on eligibility; no external funding needed; one allocation without merit-reviewed funding): https://allocations.access-ci.org/allocations-policy#eligibility
- CloudBank, "Request access to commercial cloud resources" (U.S.-based researchers and educators; the ACCESS and NAIRR Pilot routes): https://www.cloudbank.org/request-access-commercial-cloud-resources
- CloudBank home page ("No cost": NSF sponsors access to commercial cloud resources through ACCESS and the NAIRR Pilot): https://www.cloudbank.org/

Not on these pages as of 2026-12-03: the "What" criterion ("Projects with a
scientific focus, or that support a scientific study"). The 1.0.0 speaker
notes attributed it to the request-access page, which no longer states it. It stays on the slide
as the slide owner's wording. Ask CloudBank to confirm it, and drop it if it no
longer applies. The speaker-note remark that awards have a dollar limit by tier
and that larger tiers are competitive comes from `cb-award-tiers`, not from
these pages.

## Usage

```markdown
---
id: eligibility
use: catalog/cb-eligibility
---
```

No parameters. This slide is verbatim: to customise the wording for one deck,
eject it and edit the HTML directly.

```bash
python3 tools/resolve-catalog.py eject . eligibility --catalog=<plugin>/catalog
```
