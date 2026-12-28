---
id: 049
title: The ORA uses Open edX's own accordion view; our stepper is option B
date: 2026-12-16
status: accepted
audience: [designer, dev, stakeholder]
track: ICP
phase: 1
---
**Decision**

The Open Response Assessment (ORA) uses **Open edX's own accordion view**, the one SkillUp shows today. Our **stepper** (prototype and ICP section 08) becomes **option B**. It needs extra development and is still to be reviewed and approved.

The accordion has:

- a **Status** line at the top, using Open edX's messages;
- one **numbered row per step**: Your response, then Assess your response or Assess peers when the template has them, then Staff grade;
- on each learner step row, its **due date** and a **status badge** (Complete, In progress, Not available, "N completed", Waiting, Closed, Cancelled);
- **Your grade** as the last row.

The rows fold open, and the step the learner has to do next opens by itself.

The ORA covers what SkillUp runs, with no extra development:

- **Templates:** Staff only (most ORAs) and **Peer + Staff** (the Final Projects). The staff grade can come before any peer review. The peer step then reads "0 completed" and counts as done. Each criterion shows the staff grade and the peer median "waiting for peer reviews". Self only, Peer only, Self → Peer and Self → Staff stay in the demo as Studio options that SkillUp does not use.
- **Response:** one answer box per prompt. The text response is required and the file upload is optional, with Studio's "PDF and images" file types. Drafts save as the learner types ("Draft saved"). After submitting, the answers show read-only.
- **Availability:** Open edX's messages when the ORA is not open yet, has closed, or the course team cancelled the submission.
- **Available in Open edX but not used by SkillUp, so not drawn:** Learner Training, team ORAs, the leaderboard, learner resubmission, and per-criterion comments.

**Also decided (Nelson confirmed both on 16 Dec 2026)**

- **Due dates shown.** Each learner step shows its due date, as Open edX does. SkillUp leaves the Studio default, "Jan 1, 2029". Elsewhere the prototype hides due dates (decision 036 hides the Dates tab on self-paced courses).
- **Completion when the grade is published.** An ORA is a scored block. openedx/completion (`scorable_block_completion`) marks it complete when its score is published, and ora2 has no completion logic of its own. In Staff only and Peer + Staff, the ORA completes after the staff grade, not when the learner finishes their last step. This replaces the earlier prototype rule that the ORA completes after the response and the required peer reviews, without waiting for the grade.

**Why**

- **No extra development.** Nelson, 16 Dec 2026: the goal is to avoid extra development, so the format SkillUp already runs is primary.
- **SkillUp's live ORAs.** Read-only review on 16 Dec 2026 of a completed and an open Peer Review ORA in production, with a learner test account. Both use the legacy accordion, Peer + Staff, several text prompts with one rubric criterion each, an optional file, and the default 2029 due dates. The meeting with Rashid and Kirti on 15 Dec 2026, and their example document, said the same. Those materials stay private and are not in this repo.
- **The ORA microfrontend is not an option today.** `frontend-app-ora` is off by default, is not in tutor-mfe, and Open edX maintainers have said it is likely to be deprecated.

**Applied**

- **Prototype:** [PR 553](https://github.com/nvjeronimo/skillup-lms-prototype/pull/553) (open, not merged).
  - The accordion is the default.
  - The Demo menu gains *ORA layout* (Accordion / Stepper (option B)) and *ORA availability*.
  - Peer + Staff is added, along with one answer box per prompt, the dates and completion on the grade (both confirmed by Nelson on 16 Dec 2026).
- **ICP** (`Wz2TCYFVr0hD8tJNiLajLt`), section 08: still to do.
  - Draw the accordion screens.
  - Mark the existing stepper screens as option B.

**edX basis**

- **Steps and states:** ora2 v6.12.2 (Sumac) legacy templates.
  - Response states: closed, cancelled, graded, submitted, unavailable.
  - Peer states: assessment, waiting, complete, closed, unavailable.
  - Staff grade.
  - Grade states: complete, incomplete, not_started, waiting, cancelled.
- **Block fields used:**
  - `text_response` = required;
  - `file_upload_response` = optional;
  - `file_upload_type` = pdf-and-image;
  - `prompts` (several);
  - `date_config_type` = manual;
  - peer `must_grade` / `must_be_graded_by`;
  - the staff step.
- **Completion:** openedx/completion `handlers.scorable_block_completion`.

**Amended by** — [052](052-ora-reading-material-separate-unit.md) (21 Dec 2026): reading material with ORA instructions lives in a separate unit; the ORA screen does not include those blocks.

**Amended by** — [053](053-ora-self-assessment-covered.md) (21 Dec 2026): Self only is covered, with Staff only and Peer + Staff. Peer only, Self → Peer and Self → Staff stay unused.

**Amended by** — [054](054-ora-reset-not-cancelled.md) (21 Dec 2026): SkillUp resets assessments and has never cancelled them. Cancelled screens are not in use. A Reset notice is a proposal, not for dev yet.

**Amended by** — [057](057-ora-staff-grade-inside-your-grade.md) (28 Dec 2026): no Staff grade row; in Peer + Staff, the staff grade waits for the learner's peer reviews.

**Amended by** — [058](058-ora-autosave-no-save-button.md) (28 Dec 2026): the response saves on its own; the saved title is "Written response saved".
