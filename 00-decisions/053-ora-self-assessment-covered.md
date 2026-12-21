---
id: 053
title: ORA self-assessment is covered; Self only is drawn with Staff only and Peer + Staff
date: 2026-12-21
status: accepted
audience: [designer, dev, stakeholder]
track: ICP
phase: 1
---
**Decision**

SkillUp has used self-assessment before, so the ORA design covers it.

The ORA types drawn for SkillUp are **Staff only**, **Peer + Staff**, and **Self only**. Unused Open edX flows stay marked *not used*.

**Why**

Kirti Mishra requested this on 21 Dec 2026, cc Mohammad Rashid. Decision 049 had kept Self only, Peer only, Self → Peer and Self → Staff in the demo as Studio options that SkillUp does not use. Self-assessment has been used, so it is in the design.

**Design**

ICP ORA page [`9595:159380`](https://www.figma.com/design/Wz2TCYFVr0hD8tJNiLajLt/LMS-ICP-Phase-1?node-id=9595-159380), Ready frame [`9595:159381`](https://www.figma.com/design/Wz2TCYFVr0hD8tJNiLajLt/LMS-ICP-Phase-1?node-id=9595-159381). Self only screens, desktop, tablet and mobile:

| Card | State |
|---|---|
| S1 · S1.2 · S1.3 | Your response |
| S2 · S2.2 · S2.3 | Assess yourself |
| S3 · S3.2 · S3.3 | Your grade |

The accordion rows for Self only are Your response, Assess yourself, and Your grade.

**What stays not used**

Peer only, Self → Peer and Self → Staff remain Open edX flows that SkillUp does not use. In the prototype they are marked *not used*. Learner Training, team ORAs, the leaderboard, learner resubmission and per-criterion comments stay as decision 049 left them: available in Open edX, not drawn.

**Prototype** — ORA types in the Test environment menu cover Staff only, Peer + Staff and Self only; unused flows are marked *not used* ([PR 562](https://github.com/nvjeronimo/skillup-lms-prototype/pull/562), merged 21 Dec 2026).

**Amends** [049](049-ora-accordion-primary-stepper-option-b.md). Decision 049 listed only Staff only and Peer + Staff as the flows SkillUp runs, and treated Self only as unused.

**edX basis**

Self Assessment is a stock ora2 step. In Self only, the learner scores their own submission against the rubric; that self score is the grade when no staff step is present.
