---
id: 052
title: ORA reading material lives in a separate unit; the ORA screen does not include reading-instructions blocks
date: 2026-12-21
status: accepted
audience: [designer, dev, stakeholder]
track: ICP
phase: 1
---
**Decision**

Reading material with instructions for an ORA lives in a **separate unit**. The **ORA itself is a separate unit**.

The ORA screen therefore does **not** include reading material or reading-instructions blocks.

**Why**

Kirti Mishra confirmed this on 21 Dec 2026, after aligning with Mohammad Rashid and Simran. SkillUp puts each ORA's instructions (overview, steps, what to submit, extra information) in a Text component. Keeping that Text component in its own unit makes it a Reading topic. The ORA unit stays the assessment.

This also keeps [decision 023](023-scorm-ora-hard-limits.md): at most one ORA per unit.

**Design**

ICP (`Wz2TCYFVr0hD8tJNiLajLt`), ORA page [`9595:159380`](https://www.figma.com/design/Wz2TCYFVr0hD8tJNiLajLt/LMS-ICP-Phase-1?node-id=9595-159380):

- The previous ORA screens **with** reading material are kept as **Backup**.
- The duplicated screens **without** reading material are **Ready for Dev** (Ready frame [`9595:159381`](https://www.figma.com/design/Wz2TCYFVr0hD8tJNiLajLt/LMS-ICP-Phase-1?node-id=9595-159381)).
- The Ready screens start at the Topic Header, the topic tabs, the Status line and the accordion. They do not draw the instructions Text component.

The SkillUp example card EX1 still shows PDM151EN Final Project **as learners see it today**, with the Text component above the ORA. That card records current content. It is not the Ready for Dev layout of the ORA unit.

The instructions comparison (open text, Instructions tab, accordion in the Text component) stays on the same page in a section marked *Not for DEV*. Those options assumed the Text component sat in the same unit as the ORA. This decision places the reading in a separate unit instead.

**Prototype** — comparison of the three instruction layouts: [PR 560](https://github.com/nvjeronimo/skillup-lms-prototype/pull/560). SkillUp sample content (PDM151EN Final Project): [PR 561](https://github.com/nvjeronimo/skillup-lms-prototype/pull/561). Both merged 21 Dec 2026.

**Amends** [049](049-ora-accordion-primary-stepper-option-b.md). Decision 049 drew the ORA accordion. It did not place the reading material.

**edX basis**

- Open edX ranks a unit's components problem > video > other. ORA is `problem`; a Text component is `other`. A unit with Text + ORA keeps the ORA icon. A Text component in a **separate** unit becomes its own Reading topic.
- One ORA per unit remains a hard limit ([decision 023](023-scorm-ora-hard-limits.md)).
