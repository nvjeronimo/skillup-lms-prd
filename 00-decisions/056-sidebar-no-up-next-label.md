---
id: 056
title: "The course sidebar has no \"Up next\" label"
date: 2026-12-23
status: accepted
audience: [designer, dev]
track: ICP
phase: 1
---
**Decision**

Topic rows in the course sidebar do not show an "Up next" label. The My Learning cards keep theirs.

**Why**

It only added extra information to the list.

**Design**

The DS Sidebar has it off, and the ICP Ready pages follow. The property still exists on `Topic-Row`, marked retired: do not turn it on.

**Prototype**: [PR 591](https://github.com/nvjeronimo/skillup-lms-prototype/pull/591), merged 23 Dec 2026.
