---
id: 047
title: Below 767 px the player footer is icon-only Previous, the counter, and Next with its text
date: 2026-12-09
status: accepted
audience: [designer, dev]
track: ICP
phase: 1
---
**Decision** — Below 767 px the ICP player footer has one standard.

- **Previous** is the icon only (←), 44×44, aria-label *Previous*.
- **Next** is *Next →*, with the text, 44 px tall.
- Only the counter sits between them (*16 of 38*). No topic title. (Decision 045: mobile shows no title.)
- **Next** is Secondary until the topic is completed, then Primary.
- Tablet and desktop keep *Previous* as text.

The 44 px height is the large touch target that is on by default under 767 px
([changelog, 8 Oct 2026](../LMS-HANDOFF/CHANGELOG.md), prototype PR 75). The design-system small control is 36 px.
This is the mobile form of the Topic Footer Nav (decision 006: Previous, the unit info, Next, and no action
chips). *Go to next Module* and *Go to next Course* replace Next at the end of a module or a course. They are
not extra chips.

**Why**
- Nelson confirmed every point on 9 Dec 2026 (*confirmo todos*). Figma had three mobile variants, and the Ready
  for Dev frames did not agree: arrows only on 32 footers, ← plus *Next →* at 36–40 px on 15, and the text
  *Previous* on 7.
- One standard, at the 44 px phone target, is what Jira SK-12446 expects.

**Source** — Nelson, 9 Dec 2026. Figma audit of the Ready for Dev mobile footers the same day. Prototype draft
[PR 507](https://github.com/nvjeronimo/skillup-lms-prototype/pull/507).

**edX basis** — n/a. A layout of our footer. The counter is the topic position the player already has.
Completion, which turns Next Primary, is the topic's existing completion state (27 Oct 2026: Next turns Primary
on completion).

**Design** — Applied on 9 Dec 2026 to **53** mobile footers of the Ready for Dev frames (V7 30, V1/V2 14,
V10 2, V3/V4 7). Each old footer was kept in a BACKUP frame
(`9107:2218`) on the DRAFT audit page *DRAFT 2026-12-09 Footer mobile Prev/Next*
([`9104:487`](https://www.figma.com/design/Wz2TCYFVr0hD8tJNiLajLt/LMS-ICP-Phase-1?node-id=9104-487)), with a
revert list. Three untracked-video footers (`8267:21932`, `8503:22358`, `8503:22503`) moved from Primary to
Secondary because the topic is not completed. Four new mobile footer states, on the Reading page
([`9109:20443`](https://www.figma.com/design/Wz2TCYFVr0hD8tJNiLajLt/LMS-ICP-Phase-1?node-id=9109-20443)):

- First topic: Previous disabled (`9109:20444`).
- Last topic: Next disabled (`9109:20624`).
- End of module: Primary *Go to next Module* (`9109:20804`).
- End of course: Primary Success *Go to next Course* (`9109:20984`).

**Dev impact** — Below 767 px, Topic Footer Nav: Previous is icon-only, 44×44, name *Previous*; the centre is
the counter only; Next is *Next →*, 44 px tall, Secondary until the topic is completed, then Primary. From
768 px up, Previous keeps its text. Prototype draft
[PR 507](https://github.com/nvjeronimo/skillup-lms-prototype/pull/507) covers the tests and the mobile stories;
the prototype already matched. Matches the expected result of Jira SK-12446.

**Still open**
- Whether the quiz frame `5204:102561` keeps Next as Primary.
- The *MODULE/COURSE COMPLETED* caption is hidden on the end states because it does not fit 343 px. Showing it
  needs a two-line layout.

**Alternatives rejected** — Arrows only, at the old 32 px footers: rejected. ← and *Next →* at 36–40 px:
rejected; under 767 px the target is 44, not the 36 px small control. Text *Previous* on the phone: rejected;
Previous is the icon, Next keeps the word. A topic title between the buttons on the phone: rejected; the counter
only.
