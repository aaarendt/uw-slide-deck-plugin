---
id: cb-classroom-features
description: "How CloudBank Classroom works: you teach (notebooks, a link, grading), students learn in the browser, and CloudBank runs the hub (login, computing and storage, setup and support)"
kind: verbatim
brand: cloudbank
version: "1.0.0"
owner: aaarendt
---

# Description

A diagram of how a CloudBank Classroom course runs, under the heading "You
teach. CloudBank runs the hub." Two boxes sit side by side. "You teach" (prepare
notebooks, share a link, grade submissions) is on the left and "Students learn"
(open the link and log in, work in the browser, submit finished work) is on the
right. Two labelled arrows between them show an "Assignment link" going left to
right and "Completed work" coming back right to left. Below both, a wide shaded
band, "CloudBank runs the hub" (university login, computing and storage, setup
and support), is joined to each box by a light dashed line.

It is drawn in HTML and CSS with no outside artwork, logos or screenshots. The
small icons are original, decorative and `aria-hidden`. Nothing depends on
colour alone: every box, arrow and band is labelled in words. A visually hidden
paragraph describes the whole flow for screen readers.

Place it after `cb-classroom-reach`. It simplifies an architecture diagram
supplied by the slide owner. No GPUs are mentioned, on purpose.

The speaker notes cover the tools: materials organized in GitHub and shared
with nbgitpuller links (for example from the course's learning management
system), JupyterLab or RStudio for students, Otter Grader for grading, and
applying for an Explore ACCESS allocation to start.

## Tags

cloudbank, classroom, education, jupyterhub, nbgitpuller, grading, diagram, program

## Sources

Added 2026-12-04. Approval of the slide's wording is not recorded here yet.

The graphic is simplified from an architecture diagram supplied by the slide
owner on 2026-12-04. The slide owner named the original author as "claude
sonnet 5.5" (an AI model); no other credit was given. Replace this with the
human author or team if there is one.

Checked on 2026-12-04 against these pages:

- Supported by the ACCESS page: a cloud-hosted JupyterHub for teaching, with a
  browser workspace and persistent storage for each student; JupyterLab,
  RStudio and VS Code; nbgitpuller for distributing materials; grading
  extensions such as Otter Grader to collect and grade work; available to
  U.S.-based educators through an Explore ACCESS allocation; course
  environments are set up with CloudBank, not self-service.
- Login: the page says sign-in goes through CILogon with an identity provider
  you already have, and requires multi-factor authentication. It does not say
  "university login". The slide owner confirmed on 2026-12-04 that "University
  login" is accurate.
- "Setup and support": the pages say CloudBank sets up the course environment
  and that you email CloudBank support for configurations. They do not mention
  upkeep. The slide owner did not confirm "upkeep", so the slide says "Setup
  and support".
- "Submit finished work": the ACCESS page says instructors collect and grade
  work with extensions such as Otter Grader. It does not describe a student
  submit step in detail.
- Otter Grader and RStudio are listed as included on the ACCESS page only. The
  cloudbank.org educators page describes the Berkeley Data Stack (JupyterHub
  and an assignment server) and does not mention them. The notes tell the
  presenter to ask CloudBank which configurations are available.

CloudBank's program details change: re-check the slide when they do, and bump
`version` if the wording changes.

- ACCESS, "CloudBank Classroom": https://support.access-ci.org/documentation/resources/cloudbank-classroom
- CloudBank, "CloudBank For Educators": https://www.cloudbank.org/training/cloudbank-educators

## Usage

```markdown
---
id: classroom-features
use: catalog/cb-classroom-features
---
```

No parameters. This slide is verbatim: to customise the wording for one deck,
eject it and edit the HTML directly.

```bash
python3 tools/resolve-catalog.py eject . classroom-features --catalog=<plugin>/catalog
```
