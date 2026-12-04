---
id: 031
title: A topic's content stops at Container/content-max-width (1200); the video keeps the full width at half the viewport
date: 2026-10-22
status: accepted
audience: [designer, dev]
track: Foundations
phase: 1
---
**Decision** — A new token, `Container/content-max-width`, in `3. Responsive 📐`: **1200** in every mode, the same as the
platform pages' content. A topic's content (title, tabs, transcript, reading, blocks) stops at it and centres in the
content panel; `Container/content-padding` (decision 026) sits outside it. The video player keeps the full panel width;
from tablet up it opens at half the viewport, never taller than the 16:9 picture at its width, and docks only when the
learner scrolls to the transcript. Phones keep the 16:9 player.

**Why**
- Nelson, 22 Oct 2026: a max width for the content, the player full width and 50vh, shrinking only on scroll. First
  built at 800 (50rem); the same day Nelson set it to 1200, as the platform pages.

**Design** — DS variable `Container/content-max-width` (alias of the new primitive `Numeric/300 (1,200px)`), scope
Width/height. ICP: the video players of the Video page are 450 tall on desktop (50% of a 900 viewport) and 333 on
tablet (16:9 of 592); the content panels of the 1440 screens are 1112 wide, so the cap does not change them.

**Dev impact** — `CONTENT_MEASURE` = `mx-auto box-content max-w-[1200px]` (prototype PR 273, after 258); video
`min(50dvh, 56.25cqi)` from tablet up (PR 258).

**Alternatives rejected** — 800 (a reading measure of ~85 characters): narrower than the platform pages, Nelson chose
one width for both.

**Note (4 Dec 2026)** — The DS collection is now named `2. Responsive 📐` (checked in the DS file); `3. Responsive 📐` above is its earlier name. The token names are unchanged.

**Amended 4 Dec 2026 (Nelson) — SCORM is an exception.** A SCORM package keeps the full width of the content panel,
as the video player does: the course author sets the package's layout, and a 1200 cap would squeeze it. The rest of the
topic around it (title, tabs, notes, footer) still stops at `Container/content-max-width`. On phones the video player
is 16:9 of the panel: 343×193 at a 375 screen. The ICP player screens are being brought to the rule (content column
bound to the token, phone video 343×193); `Container/content-padding` was already bound and does not change.

**Video tabs and transcript in the ICP (4 Dec 2026, Nelson).** The Horizontal tabs, the transcript rows and Feedback
carry their own 24 internal padding, so the token alone cannot cap them in Figma; they are left uncapped there. Dev
follows this decision: tabs and transcript stop at the 1200 measure, with the padding outside it. The topic header and
controls are bound to `Container/content-max-width` on the Video, Overlay and Completion screens. The two
sidebar-collapsed desktop screens (panel about 1300) are not capped, so their header stays aligned with the tabs.
