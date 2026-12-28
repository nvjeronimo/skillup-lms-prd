# Decision Records — Index

47 Architecture / Design Decision Records for the SkillUp LMS. One file per decision.

## ADR format

Each record carries frontmatter (`id`, `title`, `date`, `status`, `audience`, `track`, `phase`) and a fixed body: **Decision** (one sentence) · **Why** (the verbatim rationale) · **Source** (meeting/doc + date, repo link) · **edX basis** · **Design** (Figma page + node-id deep link) · **Dev impact** (components / tokens / BRs) · **Alternatives rejected**.

- **Tracks:** **ICP** = immersive player & content types · **LMS** = platform pages (dashboard, my learning, course/program, etc.) · **Foundations** = design system / tokens / accessibility (serves both tracks).
- Dates are the decision date where documented, else `unknown`. Every record is sourced.
- Status: `accepted` · `proposed` (unresolved) · `superseded-by-NNN`.

## All decisions

| ID | Title | Track | Phase | Status | Audience | File |
|---|---|---|---|---|---|---|
| 001 | Transcript-anchored notes (raw-timestamp fallback) | ICP | 1 | accepted | designer, dev, stakeholder | [001](001-transcript-anchored-notes.md) |
| 002 | Sidebar v2 — adaptive 5-level hierarchy | ICP | 1 | accepted | designer, dev | [002](002-sidebar-v2-adaptive-hierarchy.md) |
| 003 | Button color system — brand primaries, neutral utilities | Foundations | 1 | accepted | designer, dev | [003](003-button-color-system.md) |
| 004 | `approx.` duration prefix only on inexact topic types | ICP | 1 | accepted | designer, dev | [004](004-approx-duration-prefix.md) |
| 005 | Notification grouping — hybrid (type-tabs × date sections) | LMS | 1 | accepted | designer, dev, stakeholder | [005](005-notification-grouping-hybrid.md) |
| 006 | Topic Footer Nav stays simple — no action chips | ICP | 1 | accepted | designer, dev | [006](006-topic-footer-nav-simple.md) |
| 007 | Mentor = unlimited 1:1 async messaging | LMS | 1 | accepted | designer, dev, stakeholder | [007](007-mentor-async-messaging.md) |
| 008 | AI Panel built into the player (Ask / Chat / Related) | ICP | 1 | accepted | designer, dev, stakeholder | [008](008-ai-panel-in-player.md) |
| 009 | Bookmark = pure marker, does not affect progress | ICP | 1 | accepted | designer, dev | [009](009-bookmark-pure-marker.md) |
| 010 | Cohort pace signal alongside personal progress | LMS | 1 | accepted (Phase 1 mock) | designer, dev, stakeholder | [010](010-cohort-pace-signal.md) |
| 011 | File upload UX — both drag-drop and picker | ICP | 1 | accepted | designer, dev | [011](011-file-upload-dual-ux.md) |
| 012 | Semantic color — green = LIVE (never brand red) | Foundations | 1 | accepted | designer, dev | [012](012-semantic-color-green-live.md) |
| 013 | Icon stroke weight — 1.5px under 24px, 2px at/above | Foundations | 1 | accepted | designer, dev | [013](013-icon-stroke-weight-rule.md) |
| 014 | DS v3.0 skin system — OKLCH ramps, zero raw hex | Foundations | 1 | accepted | designer, dev | [014](014-ds-v3-skin-system.md) |
| 015 | Contrast validation auto-discovers tokens from colors.css | Foundations | 1 | accepted | dev | [015](015-contrast-validation-auto-discovery.md) |
| 016 | Accessibility layer — CVD-safe states + text scale | Foundations | 1 | accepted | designer, dev | [016](016-accessibility-layer-cvd-textscale.md) |
| 017 | Accessibility architecture — values as primitives, override in CSS | Foundations | 1 | accepted | designer, dev | [017](017-accessibility-architecture-primitives-css-override.md) |
| 018 | Status chips use background tokens, never foreground | Foundations | 1 | accepted | designer, dev | [018](018-status-chips-background-tokens.md) |
| 019 | One media player, many contexts (Live scrubber-less) | ICP | 1 | accepted | designer, dev | [019](019-one-media-player-many-contexts.md) |
| 020 | "Topic Content Types" terminology + 5-point deliverable | ICP | 1 | accepted | designer, dev, stakeholder | [020](020-topic-content-types-terminology.md) |
| 021 | 10-point registration rule for a new Topic Content Type | ICP | 1 | accepted | designer, dev | [021](021-topic-type-10-point-registration-rule.md) |
| 022 | Unit-renderer architecture; Practice/Graded/Final = subsection metadata | ICP | 1 | accepted | dev, designer | [022](022-unit-renderer-architecture.md) |
| 023 | SCORM + ORA hard limits (edX-sourced) | ICP | 1 | accepted | dev | [023](023-scorm-ora-hard-limits.md) |
| 024 | Motion scale — Material names, one mode, reduced motion keeps feedback | Foundations | 1 | proposed | designer, dev | [024](024-motion-scale.md) |
| 025 | A course of a program is reached from its program, or from "Pick up where you left off" | LMS | 1 | accepted | designer, dev, stakeholder | [025](025-program-courses-entry-points.md) |
| 026 | The content section of a topic is padded with Container/content-padding (24 / 20 / 16) | Foundations | 1 | accepted | designer, dev | [026](026-content-padding-token.md) |
| 027 | Sea, a livelier brand skin from the SkillUp foundation colours (proposal in the prototype) | Foundations | 1 | superseded by 030 | designer, dev, stakeholder | [027](027-sea-brand-skin.md) |
| 028 | Corner radius by role — six role tokens and "inner radius + padding = outer radius" | Foundations | 1 | accepted | designer, dev | [028](028-radius-roles.md) |
| 029 | Audit of 21 Oct 2026 — phone player bar, demo mode, Q&A vs Discussion, graded answers, sign out | LMS | 1 | accepted | designer, dev, stakeholder | [029](029-audit-decisions-2026-10-21.md) |
| 030 | Studio, the fourth brand skin, replaces the Sea proposal | Foundations | 1 | accepted | designer, dev, stakeholder | [030](030-studio-brand-skin.md) |
| 031 | A topic's content stops at Container/content-max-width (1200); the video keeps the full width at half the viewport | Foundations | 1 | accepted | designer, dev | [031](031-content-max-width-token.md) |
| 032 | The space between sections, columns and cards comes from eight Layout/* tokens | Foundations | 1 | accepted | designer, dev | [032](032-layout-rhythm-tokens.md) |
| 033 | Running text stops at its own token, Container/text-max-width, for now the 1200 of the content column | Foundations | 1 | accepted | designer, dev | [033](033-text-max-width-token.md) |
| 034 | The Grade summary has five states; amber below the pass mark, red only once the course has ended | LMS | 1 | accepted | designer, dev, stakeholder | [034](034-grade-summary-states.md) |
| 035 | Everything is Open edX-based; a custom feature needs research and stakeholder approval | LMS | 1 | accepted | designer, dev, stakeholder | [035](035-open-edx-based-only.md) |
| 036 | The Dates tab is not shown on self-paced courses; its design is on hold | LMS | 1 | accepted | designer, dev, stakeholder | [036](036-dates-tab-hidden-self-paced.md) |
| 037 | The Course Journey sidebar is 3 of 12 columns, between 280 and 400 | ICP | 1 | accepted | designer, dev | [037](037-course-journey-sidebar-width.md) |
| 038 | A video topic shows the type · duration row and its completed badge, like every other topic | ICP | 1 | accepted | designer, dev | [038](038-video-topic-header-meta-row.md) |
| 039 | Download a certificate from its page only; cards and rows offer View and Share | LMS | 1 | accepted | designer, dev | [039](039-certificate-download-on-page-only.md) |
| 040 | Mentorship Q&A keeps "Post anonymously", as Open edX shows it when the course allows it | LMS | 1 | accepted | designer, dev | [040](040-qa-post-anonymously-stays.md) |
| 041 | YouTube videos play in YouTube's official embed only; back from YouTube, the alert asks to mark the video complete | LMS | 1 | accepted | designer, dev, stakeholder | [041](041-youtube-official-embed-only.md) |
| 042 | A course of one module and one topic opens in the ICP without our sidebar, whatever the topic type (SCORM: the canonical course-package flow replaces D1) | ICP | 1 | accepted | designer, dev, stakeholder | [042](042-single-topic-course-no-sidebar.md) |
| 043 | The Course type label shows COURSE / PROGRAM in capitals, the one exception to badges in sentence case | LMS | 1 | accepted | designer, dev | [043](043-course-type-label-in-capitals.md) |
| 044 | Under the video, Transcript / Notes / Downloads stay, with a count on Notes and Downloads | ICP | 1 | accepted | designer, dev | [044](044-notes-and-downloads-under-video.md) |
| 045 | Topic titles show no content-type prefix; the type is only the badge and its icon | ICP | 1 | accepted | designer, dev, stakeholder | [045](045-no-content-type-prefixes-in-topic-titles.md) |
| 046 | Video player subtitles — a subtitle atom, the player showing one, and a demonstration screen (planned) | ICP | 1 | accepted | designer, dev | [046](046-video-player-subtitles.md) |
| 047 | Below 767 px the player footer is icon-only Previous, the counter, and Next with its text | ICP | 1 | accepted | designer, dev | [047](047-player-mobile-footer-previous-next.md) |
| 048 | The Staff Bar's Studio link opens in the same tab, with no external-link icon; the bar shows only on the course page and in the player | LMS | 1 | accepted | designer, dev | [048](048-staff-bar-studio-link-same-tab.md) |
| 049 | The ORA uses Open edX's own accordion view; our stepper is option B; due dates shown; the ORA completes when its grade is published | ICP | 1 | accepted | designer, dev, stakeholder | [049](049-ora-accordion-primary-stepper-option-b.md) |
| 050 | Dark mode is out of scope for the whole platform in this phase; dark only on demo screens and in the prototype | ICP + LMS | 1 | accepted | designer, dev, stakeholder | [050](050-dark-mode-out-of-scope-phase-1.md) |
| 051 | Topic types with files of ours show their primary tab and Downloads, as the video does | ICP | 1 | accepted | designer, dev | [051](051-topic-tabs-primary-and-downloads.md) |
| 052 | ORA reading material lives in a separate unit; the ORA screen does not include reading-instructions blocks | ICP | 1 | accepted | designer, dev, stakeholder | [052](052-ora-reading-material-separate-unit.md) |
| 053 | ORA self-assessment is covered; Self only is drawn with Staff only and Peer + Staff | ICP | 1 | accepted | designer, dev, stakeholder | [053](053-ora-self-assessment-covered.md) |
| 054 | SkillUp resets ORA assessments and has never cancelled them; cancelled screens are not in use | ICP | 1 | accepted | designer, dev, stakeholder | [054](054-ora-reset-not-cancelled.md) |
| 055 | Like / Dislike are outside the Open edX scope; they do not show on any screen for build | ICP | 1 | accepted | designer, dev | [055](055-like-dislike-beyond-open-edx.md) |
| 056 | The course sidebar has no "Up next" label | ICP | 1 | accepted | designer, dev | [056](056-sidebar-no-up-next-label.md) |
| 057 | The ORA has no "Staff grade" row; the staff grade shows in "Your grade", after the learner's own steps | ICP | 1 | accepted | designer, dev, stakeholder | [057](057-ora-staff-grade-inside-your-grade.md) |
| 058 | An ORA response saves on its own, with one status and no "Save draft" button | ICP | 1 | accepted | designer, dev | [058](058-ora-autosave-no-save-button.md) |

## Filter by track

- **ICP** (immersive & content types): 001, 002, 004, 006, 008, 009, 011, 019, 020, 021, 022, 023, 037, 038, 042, 044, 045, 046, 047, 049, 052, 053, 054
- **LMS** (platform pages): 005, 007, 010, 025 *(more to come as the Platform Pages track develops)*, 029, 034, 035, 036, 039, 040, 041, 043, 048
- **Foundations** (design system): 003, 012, 013, 014, 015, 016, 017, 018, 024, 026, 027, 028, 032, 033

## Filter by audience

- **Stakeholder** (what / why / status): 001, 005, 007, 008, 010, 020, 052, 053, 054
- **Designer** (Figma node + tokens): 001–014, 016–022
- **Dev** (spec + BR + edX): all except pure-stakeholder framing — see especially 001, 014, 015, 018, 019, 022, 023

---

## NOTE — Two reconciliation flags

These are recorded so they stay visible; content is **not invented** here — confirm with Nelson.

1. **BR-02a exists only in Figma, not in the BA business-rules doc.** Figma `3832-18102` ("Key Decisions" / Business Logic) states a rule: *"Module auto-collapses when it reaches 100%; focus moves to next incomplete module; manual re-open wins; fires once on completion transition; drives LMS / Module Header State=Collapsed."* This **BR-02a** is **not present** in [`../LMS-HANDOFF/BA/03-business-rules.md`](../LMS-HANDOFF/BA/03-business-rules.md). **Flag: back-port into the BA doc, or drop — confirm with Nelson.**

2. **5 open product questions (BA exec summary) — `status: proposed`, not accepted.** From [`../LMS-HANDOFF/BA/01-executive-summary.md`](../LMS-HANDOFF/BA/01-executive-summary.md) "Open questions". Listed here so they are visible; no ADR asserts a resolution.

## Proposed / unresolved (status: proposed)

| # | Open question | Affects |
|---|---|---|
| Q-A | Assignment grading flow — peer-graded rubric template + grade aggregation rules not yet defined | Peer-graded Assignment, grade engine |
| Q-B | Module completion gate — strict sequential vs unlock-all-on-enroll (may differ per cohort type) | BR-06, sidebar lock state |
| Q-C | Mentor message SLA — what response time do we commit to? | BR-19, mentor staffing (see ADR 007) |
| Q-D | Certificate verification — public verifiable-hash URL vs QR + check-on-platform | BR-26, public cert endpoint |
| Q-E | i18n timing — when does multi-language kick in? | BR-40, content model + UI string externalization |
