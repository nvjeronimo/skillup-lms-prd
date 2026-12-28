---
id: 058
title: "An ORA response saves on its own, with one status and no \"Save draft\" button"
date: 2026-12-28
status: accepted
audience: [designer, dev]
track: ICP
phase: 1
---
**Decision**

An ORA response saves on its own, as Open edX does. There is no "Save draft" button in any ORA, including the open response inside a Reading.

- **One status for the whole response**, after the last prompt and before the file upload, where Open edX has it.
- **The saved title is "Written response saved"**, with "Not submitted yet. Finish it later." Uploaded files are not part of the autosave. The title was "Draft saved" until 28 Dec 2026.
- **When and how it saves does not change.** Only the way it is shown.

The Quiz keeps its own "Save draft" button: it is a different block.

**Design**

Behaviour and states: [`10012:53513`](https://www.figma.com/design/Wz2TCYFVr0hD8tJNiLajLt/LMS-ICP-Phase-1?node-id=10012-53513). DS `LMS / Autosave Status`.

**Prototype**: [PR 597](https://github.com/nvjeronimo/skillup-lms-prototype/pull/597), merged 28 Dec 2026. The new title is in [PR 599](https://github.com/nvjeronimo/skillup-lms-prototype/pull/599), open. Zeplin shows "Draft saved" until that PR is settled.

**edX basis**

edx-ora2 checks every 2 seconds and saves once the learner has not typed for 2 seconds. It keeps the last version only. The status sits between the prompts and the file upload in `oa_response.html`. Read in the current public code; the version SkillUp runs is not confirmed.

**Not decided (to ask the tech team)**

With several prompts, the status is below the screen while the learner types, so a failed save can go unseen. The proposal in PR 599 keeps the error at the bottom of the screen. On the platform the unit sits in an iframe as tall as its content, so CSS alone cannot do it: the page around the unit would have to show the message.
