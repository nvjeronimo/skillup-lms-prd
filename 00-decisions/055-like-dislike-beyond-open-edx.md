---
id: 055
title: "Like / Dislike are outside the Open edX scope; they do not show on any screen for build"
date: 2026-12-21
status: accepted
audience: [designer, dev]
track: ICP
phase: 1
---
**Decision**

Like / Dislike do not show on any screen that goes to build. They belong to *Beyond Open edX*, with Report an issue.

When nothing else is left in the feedback row, the whole row is hidden, so no empty divider lines remain.

**Design**

The items in the DS `Content-Feedback` component are bound to the `scope/beyond-edx` variable. On the ICP Ready for Dev and Ready for Review pages they are hidden.

**Prototype**: [PR 568](https://github.com/nvjeronimo/skillup-lms-prototype/pull/568), [PR 569](https://github.com/nvjeronimo/skillup-lms-prototype/pull/569) and [PR 570](https://github.com/nvjeronimo/skillup-lms-prototype/pull/570), merged 21 Dec 2026. The items show only with the "Beyond Open edX" switch on.
