# Poll and Survey

*Spec, 2 Dec 2026. Proposal screens drawn the same day (§6), not Ready for Dev. Source: the `xblock-poll` code (OpenCraft, master of 6 Aug
2026): `poll.py`, `poll.html`, `survey.html`, `poll_results.handlebars`, `survey_results.handlebars`, `poll.js`. The
version installed on our instance is TO CONFIRM.* Context: [studio-advanced-components.md](studio-advanced-components.md).

## 1 · What they are

Two blocks in one package, both in Studio's **Advanced** list.

- **Poll** (`poll`): one question, a list of answers (text, image, or both), Submit.
- **Survey** (`survey`): several questions that share one set of answers (for example *Agree / Neutral /
  Disagree*), drawn as a grid of radio buttons, then Submit. A question can carry an image.

Both share the same rules:

- **Completion:** the block completes when the learner submits (`completion` = 1.0 on vote). Opening it completes
  nothing.
- **Grade:** none. They never appear on the Progress page.
- **Submissions:** one by default. The author can allow more, or unlimited (`max_submissions` = 0), **only when
  results are private**. Studio refuses several submissions with public results.
- **Results:** after submitting, the learner sees how everyone answered (a percentage per answer, the top answer
  marked, and *Results gathered from N respondents*), unless the author set **private results**. With private
  results the learner sees only *Thank you.*; course staff get *View results* and a CSV export.
- **Feedback:** optional author text, shown after submitting (under the results, or under *Thank you.*).

## 2 · Where they live: a block inside a unit

They are not anchors: they do not own the unit's completion the way SCORM, ORA or a graded problem set do, and
nothing limits them to one per unit. So they stack with text, video and the other blocks.

- **DS:** a new `LMS / Lesson Block` kind each, *Poll* and *Survey*, next to `Problem (Knowledge check)`.
- **Topic type:** the unit icon only knows problem, video and other, so a unit holding a poll or survey shows as
  *other* (our Reading). No new topic type.
- **Open question:** a Reading with Mark as Complete that also holds an unanswered poll or survey. Does Mark as
  Complete wait for it, does Next ask, or neither? Same family as *Reading with an ORA*. Not decided.

## 3 · States to draw

| # | Poll | Survey | What the learner sees |
|---|---|---|---|
| 1 | Unanswered | Unanswered | Question(s), answers, **Submit disabled** |
| 2 | Answer picked | Some rows answered | Submit enabled only when **every row** has an answer (Survey) |
| 3 | Submitted, public results | Submitted, public results | *Results*: per answer a bar with its percentage, the learner's answer marked, the top answer emphasised; *Results gathered from N respondents*; feedback if any. The form is gone. |
| 4 | Submitted, private results | Submitted, private results | Their answer stays visible and disabled; *Thank you.*; feedback if any |
| 5 | Private, more submissions allowed | same | As 4, plus *You have used X out of Y submissions* and Submit available again |
| 6 | Submissions used up | same | As 4, inputs disabled |
| 7 | With images | With images | Poll: an image per answer. Survey: an image per question |
| 8 | Loading / error | same | Submit in progress; a save error |

Staff-only controls (*View results*, *Export results to CSV*) are out of scope: learners never see them.

Breakpoints: desktop, tablet, phone. On a phone the Survey grid cannot stay a grid: the code already shows each
answer's label next to its radio on small screens, so each question becomes a stacked list of labelled radios.
Light and dark.

## 4 · What we reuse (no new tokens)

| Need | DS piece |
|---|---|
| Answer with a radio | `Quiz · Option Row` (single select) |
| Answer with an image | `Quiz · Option Row` has no image slot: **gap**, a variant or a new part |
| Submit | `Button` Primary, as in `Quiz · Footer Actions` |
| Result bar | the progress bar, on the progress colour rule: fill `bg/info`, straight ends, green only for *completed*, so **never green** here |
| *Thank you.* and feedback | `Inline Alert` (Info), or plain text: to decide |
| Survey grid | **gap**: no table or matrix component in the DS |

## 5 · Open points

- **Mobile app:** the Open edX support table says Poll is not supported in the mobile app and Survey is. TO
  CONFIRM for our app.
- **Answer the poll before the results?** The block shows results only after voting. Nothing to change; written
  down so nobody designs a *see results first* link.
- **The Reading + poll completion question** in §2.
- **Which courses use them:** none known yet (see the open question in the Hub).

## 6 · Figma (proposal, 2 Dec 2026; parts rebuilt 4 Dec)

[ICP › Topic Content Types Discovery › section 10 · Poll · Survey](https://www.figma.com/design/Wz2TCYFVr0hD8tJNiLajLt/LMS-ICP-Phase-1?node-id=8837-218206). Not Ready for Dev.

- **Local component sets** in the ICP, built from DS instances: *Poll (local · proposal)* with 12 states (the 8 of §3,
  with loading/error split into *Saving* and *Save error*, plus the image states below), and *Survey (local · proposal)* with 10
  desktop states (more submissions, used up and saving added later the same day) and 3 phone states (stacked list of Option-Rows per question).
- **Screens:** the Reading page with the block in place. Poll unanswered and results, Survey unanswered and results
  on desktop; Poll on tablet; Poll, Survey and Survey results on phone; one desktop and one phone in SKO Dark.
- **Poll with images:** Studio takes an optional image URL (and alt text) per Poll answer; the Survey takes it per
  question. Two more Poll states, *With images · picked* and *Results · public · with images* (image left of the
  label and bar), and four screens: answer picked and results on desktop, tablet, phone. On a phone the image
  sits above the label, full width of the option, with the radio and label below it (Nelson, 2 Dec 2026): a
  third state, *With images · picked · phone*, used by the phone screen. Desktop and tablet keep the image left.
- **DS gaps, built as local stand-ins**, waiting for Nelson's OK before anything goes into the DS:
  1. an image slot in `Option-Row`;
  2. `Option-Row` *Selected + Disabled*, for the chosen answer under private results (*Selected* stands in);
  3. a grid / matrix for the Survey on desktop and tablet. The DS `Table` has no radio cell.
- **Local parts (4 Dec 2026):** no detached copies or hand-drawn parts; anything the DS lacks is built atom →
  molecule → set from DS instances, and every use in the sets is an instance:
  - *Option row + image* (`8931:26177`): Layout Row / Card × State Default / Selected, DS `Checkbox` (Radio) inside,
    label as a text property, image as a fill override. Gap 1.
  - *Survey grid cell* (`8931:26339`): Kind Header / Answer / Result / Result · picked, DS `Checkbox` inside. Gap 3, atom.
  - *Survey grid row* (`8931:26503`): Type Header / Question / Question · image, three cell instances. Gap 3, molecule.
  - *Poll result row* (`8931:27181`): Image False / True; option, share, DS `Progress bar`, and a *Your answer*
    switch that shows a DS `Badge` (Soft, sm, Brand). *Your answer* was plain text before 4 Dec.
  The four sit under the DS gaps sheet in section 10.
- **Stand-in limits:** the Survey grid cells are 120 wide with `sm` radios; the cell must be the click target
  (44 px minimum) when it goes into the DS. Gaps and paddings inside the stand-ins are unbound numbers.
- **DS gaps sheet:** the three gaps side by side, in the same section (*DS gaps · 3 stand-ins to approve*).
- **Proposals, not decisions:** *Thank you.* as an `Inline Alert` (Info); Mark as Complete kept as in today's Reading
  while the §2 question is open.

