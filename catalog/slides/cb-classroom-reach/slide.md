---
id: cb-classroom-reach
description: "How widely CloudBank Classroom is used: number of schools and students, mostly community colleges, beside a classroom photo"
kind: parameterized
brand: cloudbank
version: "1.0.0"
owner: aaarendt
params:
  schools: "Nearly 40"
  students: "About 2,000"
  period: "2026"
---

# Description

Shows how widely CloudBank Classroom is used. Text fills the left half and a
photograph of a classroom fills the right half, cropped to fit; no text sits
over the photo. The heading is "Classrooms across the country use CloudBank".
Two large figures follow, schools and students, then one line: "Community
colleges, universities and high schools, from California to New York". A
source line gives the period and the photo credit.

Place it after `cb-research-and-classroom` and before `cb-classroom-features`.

The speaker notes say community colleges are the main story, most of the
schools and most of the students, and suggest only rounded figures when
speaking. The partnership with 2i2c (see the `cb-research-and-classroom` notes)
is an optional example.

## Parameters

- `schools` (optional): Number of schools using CloudBank Classroom. Default:
  `"Nearly 40"`.
- `students` (optional): Number of students. Default: `"About 2,000"`.
- `period` (optional): The period the figures cover, shown in the source line
  and the speaker notes. Default: `"2026"`.

The defaults are rounded from the figures in Sources. Update them and bump
`version` when CloudBank publishes new ones; a deck can set newer ones in its
brief meanwhile. Long values wrap beside the photo.

## Assets

`assets/classroom.jpg`: a photograph of people working on laptops at tables in
a large classroom, with wall monitors showing notebooks. It is a 1600 px wide
JPEG with camera and date metadata removed (the supplied original was
4592 × 3448 px, 9 MB). The resolver copies it into the deck at
`assets/images/catalog-cb-classroom-reach/`, and `publish.sh` embeds it in the
published file. The alt text describes the scene only; it does not name a
school or program.

## Tags

cloudbank, classroom, education, community-colleges, reach, figures, photo, program

## Sources

Added 2026-12-04. Approval of the slide's wording is not recorded here yet.

Figures: the CloudBank Classroom allocations table supplied by the slide owner
on 2026-12-04, headed "Winter 2026" with an April '26 column: 39 institutions
and 2,011 students, shown as "Nearly 40" and "About 2,000". School types are
inferred from the institutions' names. The slide owner confirmed on 2026-12-04
that most of the schools and students are community colleges, that the list
includes high schools, and that the schools range from California to New York.
The school-by-school table is not stored in this repository.

Photo: eScience Institute, University of Washington, licensed CC BY 4.0
(source and license stated by the slide owner on 2026-12-04). The slide owner
confirmed that everyone recognizable in it is an adult and that consent or a
release covers this use. CC BY 4.0 requires attribution, so the credit is on
the slide's source line; keep it if you eject the slide. The photo is
redistributed in this repository and in decks that use the slide.

## Usage

```markdown
---
id: classroom-reach
use: catalog/cb-classroom-reach
params:
  schools: "Nearly 40"
  students: "About 2,000"
  period: "2026"
---
```

To customise beyond the params, eject it and edit the HTML directly.

```bash
python3 tools/resolve-catalog.py eject . classroom-reach --catalog=<plugin>/catalog
```
