---
id: 046
title: Video player subtitles — a subtitle atom, the player showing one, and a demonstration screen (planned)
date: 2026-12-09
status: accepted
audience: [designer, dev]
track: ICP
phase: 1
---
**Decision** — Prepare subtitles on the video player, in three parts: (a) a subtitle atom in the design system;
(b) the video player component with a subtitle showing; (c) a demonstration screen with the subtitle playing over
the video. The design is **planned, not yet designed**. No approved screen changes.

**Why**
- Nelson, 9 Dec 2026, on a voice call after a meeting with Kirti Mishra and Mohammad Rashid about open points in
  the ICP and the LMS. He asked for the state in which a subtitle is playing over the video, and rated the work
  simple. The same call fixed the three parts above.
- Style, the language menu, the CC toggle, and tablet, mobile and docked behaviour are not decided yet, so the
  work starts on a DRAFT page and a draft pull request.

**Source** — Nelson, voice call, 9 Dec 2026, after a meeting with Kirti Mishra and Mohammad Rashid.

**edX basis** — An Open edX video can carry transcript tracks. This decision is how a subtitle is shown on our
player. It does not change what Studio stores. The caption controls are not designed yet.

**Design** — First a DRAFT page in Figma, *LMS ICP Phase 1*, Video page. Ready for Dev reference
[`9187:851`](https://www.figma.com/design/Wz2TCYFVr0hD8tJNiLajLt/LMS-ICP-Phase-1?node-id=9187-851). Then a
draft pull request in the prototype. No approved screen is touched.

**Dev impact** — None until the draft exists. When it does: a subtitle atom, the video player component with a
subtitle visible, and one demonstration screen of the subtitle playing over the video. Do not change Ready for
Dev frames for this.

**Still open** — Subtitle style (size, background, position above the controls), the language menu, the CC
toggle, and how it behaves on tablet, mobile and the docked video.

**Alternatives rejected** — Drawing the subtitle onto the approved Video screens: rejected; a DRAFT page first,
then a draft pull request.

**Amended 10 Dec 2026: designed and promoted** (Nelson) — The DRAFT page *DRAFT 2026-12-10 · Video subtitles (046)*
moved to the Video Lessons Ready for Dev page (Light), Row 11: the topic page with a subtitle on screen on desktop 1440,
tablet 960, mobile 375 and the docked player, the player with CC off, CC on and the CC menu open (the menu is a
proposal, not in the prototype), and the annotation of defaults and open questions. The components
`LMS/ICP/Player/Subtitle` and `LMS/ICP/Player/Subtitle-Menu` are still local to the ICP file and are to move to the SKO
DS. The Dark board does not have these screens yet.

**Amended 12 Dec 2026: the background follows the sentence** (Nelson) — A wrapped caption no longer sits in one
block as wide as the space it wrapped in. Each line has its own `bg/overlay` box, as wide as that line's text, and
the lines stack with no gap (line height 28 = the 20 px text line plus 4 + 4 padding, so the 70% overlay never
doubles where two lines meet). Maximum line width: the video width minus 28 px on each side, which is 16 px plus the
12 px text padding that line breaking does not count. Prototype PR 535 (`.caption` / `.captionText` in
`components/organisms/VideoPlayer.module.css`). In the SKO DS, `LMS/ICP/Player/Subtitle` now holds one frame per
line (Line 1, Line 2); the Ready for Dev screens set the text per line once the library update is accepted.
