---
id: cb-recommended-uses
description: "CloudBank recommended uses: good fit (including modest-scale AI and LLM workloads) vs. better elsewhere"
kind: verbatim
brand: cloudbank
version: "1.0.0"
owner: aaarendt
---

# Description

Which workloads CloudBank is meant for. Two columns under the heading "Is your
project a good fit?": "Good fit" lists six uses (small-scale research
production services, modest-scale AI and LLM workloads, testing software
scalability, unique hardware or cloud services, distributed-cloud and network
studies, hosting tools, datasets and gateways), and "Better elsewhere" lists
large-scale compute and GPU-intensive workloads, with a line sending them to
on-premises ACCESS or NAIRR resources. Sources are linked in the footer line.

Place it after `cb-eligibility`, which says who can apply.

The on-slide text is condensed to fit the 1.5rem minimum font size. The
speaker notes quote CloudBank's recommended-use text and its "not intended"
sentence word for word, then add what to say about LLM services.

## Tags

cloudbank, recommended-uses, good-fit, llm, program

## Sources

Split from `cb-eligibility` 1.0.0, which the slide owner accepted on
2026-11-02. The wording was re-checked against the pages below on 2026-12-03.
CloudBank's program details change: re-check the slide when they do, and bump
`version` if the wording changes. Approval of the new wording is not recorded
here yet.

- CloudBank, "Request access to commercial cloud resources" (recommended uses and the "not intended" sentence): https://www.cloudbank.org/request-access-commercial-cloud-resources
- CloudBank, LLM access (LLM services through CloudBank, and the warning that some frontier models may be unavailable on CloudBank AWS accounts): https://www.cloudbank.org/training/llm

Adding "LLM" to the AI use ("Modest-scale AI and LLM workloads") is the slide
owner's wording. The request-access page says "AI workloads that are modest in
scale"; the LLM access page supports that LLM services are available through
CloudBank.

## Usage

```markdown
---
id: recommended-uses
use: catalog/cb-recommended-uses
---
```

No parameters. This slide is verbatim: to customise the wording for one deck,
eject it and edit the HTML directly.

```bash
python3 tools/resolve-catalog.py eject . recommended-uses --catalog=<plugin>/catalog
```
