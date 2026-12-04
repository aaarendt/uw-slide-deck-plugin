---
id: cb-rule-of-thumb-costs
description: "Rule-of-thumb cloud prices: a $1/hour workstation or GPU machine, storing and downloading 1 TB, and what a machine left on for a month costs"
kind: verbatim
brand: cloudbank
version: "2.0.0"
owner: aaarendt
---

# Description

Three round-number prices for sizing a cloud project before opening a cost
calculator, shown as three large tiles under the lede "A few numbers to anchor
your estimate": **$1/hour** for a powerful workstation or a single-GPU machine,
**$23/month** for storing 1 TB you use often, and **$90** for downloading 1 TB
out of the cloud. "Single-GPU machine" means the NVIDIA A10G example
(g5.xlarge), not any GPU. A shaded callout below gives the cost of a $1/hour
machine left on for a month, the most common source of surprise bills. Pairs
well before `cb-process`, whose first step is estimating costs, and answers the
surprise-bill quote in `cb-what-weve-heard`.

Version 1.1.0 showed six price rows in two columns. Version 2.0.0 shows only
the three tiles; the laptop-class VM price, instance types, GPU quota advice,
cold archive, retrieval and free-upload details are now in the speaker notes
only, with the three on-slide figures first.

## Tags

cloudbank, costs, pricing, budget, estimate, gpu, storage, egress, program

## Sources

Adapted from a slide supplied by the slide owner on 2026-11-03. Prices checked
on 2026-11-03 against AWS on-demand prices in US East (N. Virginia), using the
AWS price list of 2026-09-28 as reported by the pages below.

- Hot object storage: S3 Standard, first 50 TB, $0.023/GB-month (on the slide
  as $23 a month for 1 TB).
- Cold archive: S3 Glacier Deep Archive, $0.00099/GB-month (notes only).
- Data egress: data transfer out to the internet, first 10 TB, $0.09/GB after
  the first 100 GB a month free (on the slide as $90 for 1 TB). Added to the
  owner's list; not on the source slide.
- Laptop-class VM: m7i.large (2 vCPUs, 8 GiB), $0.1008/hour (notes only).
- Workstation: m7i.4xlarge (16 vCPUs, 64 GiB), $0.8064/hour (on the slide as
  $1/hour).
- A10G GPU: g5.xlarge (4 vCPUs, 16 GiB, 1 A10G), $1.006/hour on demand (on the
  slide as $1/hour). The source slide said about $2/hour on demand; the slide
  uses the current figure. Spot is no longer quoted: version 1.1.0 recorded
  $0.46 to $0.60/hour and "often about half", but on 2026-12-04 the DoiT page
  showed $0.80 to $0.97/hour across us-east-1 zones (4 to 20% off), so the
  figure was dropped from the notes at the slide owner's request.
- The $730 callout: $1/hour × 730 hours (an average month).

On 2026-12-04 the on-demand, storage and egress figures above were re-read on
the Upstash and DoiT pages and still match. The AWS pages themselves load
prices with JavaScript and could not be read directly, so the "checked on"
date and the slide's source line above are unchanged.

Prices change. Re-check every row when the slide is revised and bump
`version` if any figure changes.

- Amazon S3 pricing: https://aws.amazon.com/s3/pricing/
- Amazon EC2 on-demand pricing: https://aws.amazon.com/ec2/pricing/on-demand/
- Upstash, "AWS S3 Pricing Explained (2026)" (October 2026 figures): https://upstash.com/blog/aws-s3-pricing-explained-2026
- DoiT, g5.xlarge in us-east-1 (on-demand and spot): https://www.doit.com/compute/compute/aws/us-east-1/g5.xlarge
- DoiT, m7i.large in us-east-1 (also lists m7i.4xlarge): https://www.doit.com/compute/spot/us-east-1/m7i.large

## Usage

```markdown
---
id: costs
use: catalog/cb-rule-of-thumb-costs
---
```

No parameters. This slide is verbatim: to customise the prices for one deck,
eject it and edit the HTML directly.

```bash
python3 tools/resolve-catalog.py eject . costs --catalog=<plugin>/catalog
```
