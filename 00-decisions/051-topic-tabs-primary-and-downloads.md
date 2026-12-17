---
id: 051
title: Topic types with files of ours show their primary tab and Downloads, as the video does
date: 2026-12-17
status: accepted
audience: [designer, dev]
track: ICP
phase: 1
---
**Decision**

The tabs the dev team built under the video carry to the other topic types that have files of ours. Each shows its **primary tab and Downloads (n)**, in the default Open edX scope too:

| Topic type | Tabs |
|---|---|
| Video | Transcript · Notes (n) · Downloads (n), unchanged ([decision 044](044-notes-and-downloads-under-video.md)) |
| ORA (Final Project) | Project · Downloads (n) |
| Lab with downloads | Lab · Downloads (n) |
| Lesson Page | Lesson · Downloads (n) |
| Podcast | Episode · Downloads (n) |
| VILT | Session or Recording · Downloads (n) |
| Reading, quiz, SCORM, partner lab, YouTube | no tab bar, unchanged |

The graded assignment, a non-SCORM activity and the blocked topic follow the same rule.

**What does not change**

- **Notes stay on the video.** A note anchors to a transcript line.
- **Reading still has no Downloads tab** (17 Sep 2026). Its files are linked in the body.
- **Quiz, SCORM, partner lab and YouTube** have no files of ours, so they have no tab bar.

**Why**

Nelson, 17 Dec 2026: the dev team already built the tab row under the video, so replicating it for the other types should be easy. It reuses the same component and the same Downloads list. No new content type.

**Amends** [035](035-open-edx-based-only.md) and [044](044-notes-and-downloads-under-video.md). Decision 044 kept every type except the video as decision 035 had it (no Downloads tab in the Open edX scope).

**Prototype** — PR [558](https://github.com/nvjeronimo/skillup-lms-prototype/pull/558).

**Design** — the Ready for Dev screens of these types get the tab row under the Topic Header, as on the video screens.

**Not decided here**

- What Downloads shows when a topic has no files: the empty state of the video's Downloads tab, or no Downloads tab at all.
