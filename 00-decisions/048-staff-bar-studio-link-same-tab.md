---
id: 048
title: The Staff Bar's Studio link opens in the same tab, without an external-link icon; the bar shows only on the course page and in the player
date: 2026-12-16
status: accepted
audience: [designer, dev]
track: LMS
phase: 1
---
**Decision**

The Staff Bar (DS `LMS / MasqueradeWidget`, and `LMS / Staff Sheet` on a phone) links to Studio:

- **Course page:** the link reads *View course in Studio* and opens the course outline, `/course/{courseId}`.
- **Player:** the link reads *View unit in Studio* and opens the current unit, `/container/{unitId}`.

The link opens in the **same browser tab**. It always uses the staff member's own login, whoever they are viewing as. The button has **no external-link icon**.

The Staff Bar shows only on the **course page** and in the **courseware (player)**. It does not appear on Dashboard, My Learning or any other platform page.

**Why**

- **The behaviour on SkillUp today.** Kirti Mishra confirmed on 16 Dec 2026 that Studio opens in the same tab and that the bar appears only on the course page and in the courseware.
- **What the icon means.** Navdeep Malhotra, 16 Dec 2026: the external-link icon means "external link / open in new tab". Use it only when the link opens a new tab because the user is leaving SkillUp. A same-tab link should not carry it.
- **Open edX.** Both labels follow the Open edX default (frontend-base `MasqueradeBar` / `StudioLink`), which Nelson adopted on 15 Dec 2026 (decision 035: everything is Open edX-based).

**Applied**

- **Prototype:** [PR 548](https://github.com/nvjeronimo/skillup-lms-prototype/pull/548) (labels, merged) and [PR 552](https://github.com/nvjeronimo/skillup-lms-prototype/pull/552) (no icon; bar on the course page and in the player only).
- **DS** (`c7EUDrQwP8si08aPipDSIV`): the external-link icon is hidden in the Studio Link Button of the 8 desktop MasqueradeWidget variants and the 6 Staff Sheet states, and both descriptions are updated. This is unpublished until Nelson publishes.
- **ICP** (`Wz2TCYFVr0hD8tJNiLajLt`, Platform Pages – Ready for Dev, Staff Bar section `9303:204343`):
  - The icon is hidden on all 18 Studio buttons.
  - The SB1 context text is updated.
  - The Dev Notes `9502:1019815` record this behaviour.

**edX basis**

The Studio link is `studio_access` / `StudioLink` in frontend-base. It has no `target="_blank"`, so it opens in the same tab. The URL is `/container/{usage_key}` inside a unit and `/course/{course_key}` elsewhere. Masquerade is `View this course as`. Both live in the course experience only, not on learner-wide pages.
