---
id: 054
title: SkillUp resets ORA assessments and has never cancelled them; cancelled screens are not in use
date: 2026-12-21
status: accepted
audience: [designer, dev, stakeholder]
track: ICP
phase: 1
---
**Decision**

SkillUp has **never cancelled** an ORA assessment. They only **reset** assessments.

Cancelled screens are **not in use**. A Reset notice is a **proposal**, not for dev yet.

**Why**

Kirti Mishra confirmed this on 21 Dec 2026, with Simran. Decision 049 included Open edX's cancelled message because the platform supports it. SkillUp does not use that path.

**Design**

ICP ORA page [`9595:159380`](https://www.figma.com/design/Wz2TCYFVr0hD8tJNiLajLt/LMS-ICP-Phase-1?node-id=9595-159380):

- Cancelled screens **A7**, **A7.2** and **A7.3** moved to the Archive section [`9746:71692`](https://www.figma.com/design/Wz2TCYFVr0hD8tJNiLajLt/LMS-ICP-Phase-1?node-id=9746-71692), marked *Not in use at SkillUp (Not for DEV)*.
- The **Cancelled** badge remains in the design system and on the ORA badges showcase. Open edX supports cancellation (staff Remove submission); it is kept for a future phase.
- Ready for Dev availability states are **not open yet** and **closed**. Cancelled is not a Ready for Dev state.

**Reset notice — proposal, not for dev**

Open edX can reset an ORA (Reset attempts / Delete state) and then shows an empty ORA with no message. A **Reset notice** proposal was added:

- Figma: section [`9746:93256`](https://www.figma.com/design/Wz2TCYFVr0hD8tJNiLajLt/LMS-ICP-Phase-1?node-id=9746-93256), cards **R1** (desktop) and **R1.3** (mobile), marked *needs development · Not for DEV*.
- Prototype: a toggle in the Test environment menu ([PR 562](https://github.com/nvjeronimo/skillup-lms-prototype/pull/562), merged 21 Dec 2026). After a reset, an info alert reads *Your response was reset* until the learner submits again.

The notice needs development, so it is a proposal. It is not Ready for Dev.

**Prototype** — unused Cancelled is marked *not used*; Reset by the course team and the Reset notice live in the Test environment menu ([PR 562](https://github.com/nvjeronimo/skillup-lms-prototype/pull/562)).

**Amends** [049](049-ora-accordion-primary-stepper-option-b.md). Decision 049 included Open edX's cancelled message among the availability states drawn for SkillUp.

**edX basis**

- Cancelled: ora2 response and grade state `cancelled`, after staff Remove submission.
- Reset: staff Reset attempts / Delete state. The learner sees the ORA ready to start again. Open edX shows no reset message of its own.

**Not decided here**

- Whether the Reset notice is approved for build, and its final copy.
