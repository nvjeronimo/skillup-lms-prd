---
id: 045
title: Topic titles show no content-type prefix; the type is only the badge and its icon
date: 2026-12-03
status: accepted
audience: [designer, dev, stakeholder]
track: ICP
phase: 1
---
**Decision** — Text prefixes such as *Reading:*, *Video:*, *Hands-on Lab:*, *Practice Quiz:*, *Graded Quiz:*,
*Final Project:* and *(1 Question)* are not shown in topic titles. The type is shown only by the type badge with
its icon.

**Scope** — As implemented in prototype draft [PR 506](https://github.com/nvjeronimo/skillup-lms-prototype/pull/506):
the Course Journey sidebar (desktop, the collapsed rail, the mobile drawer), the topic header, the Previous/Next
footer on tablet and desktop (mobile shows no title), the Course Detail outline, dashboard cards and *Up next*,
in-course search, and the browser tab title. All breakpoints, and the completed, in progress and locked states.

**Exceptions**
- The Dates tab and the calendar keep the Open edX pattern *Module 1 · Graded Quiz: …*.
- A title where the word is part of the real name stays (*Reading a threat report critically*, *Capstone
  Project: …*).
- Dashboard *Due this week* may show the type in brackets after the title.
- The collapsed rail's aria-label reads *title, type, status*, for screen readers.

**Why**
- Nelson, 3 Dec 2026, from the same design QA of the learning-demo. The prefixes repeat the type the badge already
  shows, so the title would state it twice.
- This is the design answer to open question 6 in
  [`../LMS-HANDOFF/course-details-metadata-map.md`](../LMS-HANDOFF/course-details-metadata-map.md) (the August board
  and §12.5): what happens to the title prefixes. The question of deriving the topic type is not decided here.

**Source** — Nelson, 3 Dec 2026. Prototype draft
[PR 506](https://github.com/nvjeronimo/skillup-lms-prototype/pull/506).

**edX basis** — The outline title is the unit's `display_name` (metadata map, topic row). On the course checked on
21 Aug, authors had written the type into that name (*Video: Course Introduction*, *Video: Podcast: …*), and the
platform appends *(N Questions)* on a graded quiz (field 24). The Dates tab and the calendar keep Open edX's own
*Module 1 · Graded Quiz: …* line. Stripping the prefix everywhere else is presentation (decision 035). Still open,
for Sam: whether the prefixes come from the titles in Studio or from how the outline builds them.

**Design** — No approved screen changed for this rule. The prototype draft is PR 506. Figma titles that already
omit the prefix stay as they are; a title that still carries one loses it when that screen is next touched.

**Dev impact** — Do not render a content-type prefix, or *(N Question)* / *(N Questions)*, in the topic title on
the surfaces in Scope. Keep the type badge and its icon. Apply the four exceptions above. The collapsed rail
exposes *title, type, status* in the accessible name, since the rail does not show the badge as text.

**Alternatives rejected** — Leaving the prefix in the title beside the badge: rejected, the type is stated twice.
Stripping a word that belongs to the real title: rejected. Dropping the prefix on the Dates tab and the calendar:
rejected, those keep the Open edX pattern.
