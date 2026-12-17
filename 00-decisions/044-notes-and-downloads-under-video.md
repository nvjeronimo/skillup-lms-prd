---
id: 044
title: Under the video, Transcript / Notes / Downloads stay, with a count on Notes and Downloads
date: 2026-12-03
status: accepted
audience: [designer, dev]
track: ICP
phase: 1
---
**Decision** — Under the video, the section stays as Sam built it on the learning-demo: three tabs, **Transcript /
Notes / Downloads**, with a count on the last two (for example *Downloads 2*). Mirror that in Figma first, then in
the prototype. *Unable to load downloads* on the learning-demo is a dev defect, not a design to copy.

**Why**
- Nelson, 3 Dec 2026, after a design QA of Sam's learning-demo (the Open edX learning MFE on the dev environment).
  The three tabs, with a count on Notes and Downloads, are the presentation to keep.
- The work starts on a DRAFT page so no approved screen changes while it is mirrored.

**Source** — Nelson, 3 Dec 2026, design QA of the learning-demo.

**edX basis** — The learning MFE already shows Transcript, Notes and Downloads under the video. This copies that
presentation. It adds no content type. The load error is a defect in that build, not a state to design.

**Design** — *LMS ICP Phase 1*, Video page. Ready for Dev reference
[`9187:851`](https://www.figma.com/design/Wz2TCYFVr0hD8tJNiLajLt/LMS-ICP-Phase-1?node-id=9187-851), which already
shows Notes and Downloads with a count. Work started as a DRAFT page (*DRAFT 2026-12-03 Notes + Downloads (Sam)*).
No approved screen was changed.

**Prototype** (10 Dec 2026, PR [508](https://github.com/nvjeronimo/skillup-lms-prototype/pull/508), merged) — A
video topic shows Transcript / Notes (n) / Downloads (n) in both scopes, the default Open edX scope included. On a
phone (under 768 px) the row is tighter so the Downloads count is not cut at 375 px. YouTube and the other topic
types are unchanged.

**Dev impact** — Video topic, the block under the player: three tabs, Transcript / Notes / Downloads; Notes and
Downloads show a count. Do not design or build an *Unable to load downloads* state from the learning-demo. Reading
keeps no Downloads tab (17 Sep 2026): this is the video topic only.

**Not decided here**
- What each tab shows when it is empty or fails to load.
- Whether Downloads keeps *Download all resources*. Decision 039 is the certificate page only. Reading has no
  Downloads tab.

**Amends 035, video topic only** (Nelson, 10 Dec 2026) — Decision 035 and the prototype's Open edX scope hid the
Notes and Downloads tabs (they were custom rows of the Open edX fit audit). For the video topic they now show in
the Open edX scope too, because the Open edX learning app shows them under the video. Every other topic type
keeps 035 as it was.

**Amended 10 Dec 2026: adding a note shows in both scopes** (Nelson) — The Notes tab showed in the Open edX scope,
but the ways to add a note were still hidden there (tagged as custom: Open edX notes cannot anchor to a transcript
line), so Notes always read 0. Now **Add Note** (Transcript tab), **Note** beside the active line and the note dot
show in both scopes. A note is saved at a moment of the video, the line's timestamp. The Notes empty state names
those two controls instead of a "+ button below" that did not exist. Prototype: PR
[524](https://github.com/nvjeronimo/skillup-lms-prototype/pull/524). Rejected: keeping it hidden and only fixing the
empty-state copy, because it left the Notes tab a dead end in the default scope.

**Alternatives rejected** — Treating *Unable to load downloads* as a design: rejected, it is a dev defect. Editing
the approved Ready for Dev screens in place: rejected; the mirror starts on a DRAFT page.

**Amended 10 Dec 2026: the Figma screens are promoted** (Nelson) — The DRAFT page *DRAFT 2026-12-03 Notes + Downloads (Sam)*
moved to the Video Lessons Ready for Dev page (Light). Notes with content replaces the approved desktop screen (Card 2);
its hint reads *Create notes from the Transcript tab — select a line, then click Add Note.* on every Notes screen, Light
and Dark. Row 9 holds the edge cases: Notes empty (no cards, no Notes count, only the hint under the tabs), Downloads
empty and Downloads error, each with its note. The search field and the tag filter are not in the ICP. Prototype:
[PR 525](https://github.com/nvjeronimo/skillup-lms-prototype/pull/525) and
[PR 526](https://github.com/nvjeronimo/skillup-lms-prototype/pull/526), merged. The open questions on that DRAFT page
(the tab container, *Download all resources*, the count in the error state) are not answered by this promotion.

**Amended by** — [051](051-topic-tabs-primary-and-downloads.md) (17 Dec 2026): ORA, a lab with downloads, Lesson Page, Podcast and VILT now show their primary tab and Downloads too. Notes stay on the video.
