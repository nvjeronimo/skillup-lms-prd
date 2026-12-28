---
id: 057
title: "The ORA has no \"Staff grade\" row; the staff grade shows in \"Your grade\", after the learner's own steps"
date: 2026-12-28
status: accepted
audience: [designer, dev, stakeholder]
track: ICP
phase: 1
---
**Decision**

1. **No "Staff grade" row.** That step asks nothing of the learner. Its status shows as a badge in "Your grade": Not started, Not completed, Waiting for staff grade or Waiting for assessments. Once there is a grade, the title shows the points and there is no badge.
2. **The grade waits for the learner's steps.** SkillUp staff use the standard staff grading form. With that form, Open edX holds the staff grade until the learner has finished the peer reviews. This affects **Peer + Staff** only.
3. **Who assessed what.** In Peer + Staff, each criterion in "Your grade" shows what the staff and the peers chose. Only the assessment that decides the grade shows points.
4. **One step open at a time.** Completing a step closes it and opens the next one. A finished step can be opened again from its header.

**Why**

Mohammad Rashid confirmed on 28 Dec 2026, with Simran, that staff use the standard form, and that removing the row is a small frontend change.

**Design**

ICP Ready frame [`9761:19875`](https://www.figma.com/design/Wz2TCYFVr0hD8tJNiLajLt/LMS-ICP-Phase-1?node-id=9761-19875), desktop, tablet and mobile:

| Card | State (Peer + Staff) |
|---|---|
| A1 | Your response |
| A2 | Assess peers |
| A12 | Staff have graded; the grade is held until the peer reviews are done |
| A8 | Waiting for the staff grade |
| A3 | Graded |

The screens are Ready for Dev and in Zeplin since 28 Dec 2026. A staff override, which releases the grade at once, is drawn as an exception and is not for dev: [`9978:51360`](https://www.figma.com/design/Wz2TCYFVr0hD8tJNiLajLt/LMS-ICP-Phase-1?node-id=9978-51360).

**Prototype**: [PR 592](https://github.com/nvjeronimo/skillup-lms-prototype/pull/592), [PR 594](https://github.com/nvjeronimo/skillup-lms-prototype/pull/594), [PR 595](https://github.com/nvjeronimo/skillup-lms-prototype/pull/595), [PR 596](https://github.com/nvjeronimo/skillup-lms-prototype/pull/596) and [PR 598](https://github.com/nvjeronimo/skillup-lms-prototype/pull/598), merged 24 to 28 Dec 2026.

**Amends** [049](049-ora-accordion-primary-stepper-option-b.md), which had a Staff grade row and let the staff grade show before any peer review, with the peer step at "0 completed". That only happens with an override.

**edX basis**

In edx-ora2, a grade from the standard form (`full-grade`) does not override the learner's step requirements. A regrade (`regrade`) does, and releases the grade at once. Read in the current public code; the version SkillUp runs is not confirmed.

**Not decided (asked to Rashid)**

- Do learners already have to finish the peer reviews before they see the staff grade today?
- What does the team do when there are no peer responses to review? The learner would not see the grade, even after staff have graded.
