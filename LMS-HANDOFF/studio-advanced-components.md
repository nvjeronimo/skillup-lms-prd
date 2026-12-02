# Studio · Advanced components (discovery)

*First pass, 2 Dec 2026. Source: screenshots of our Studio that Nelson was shown on 2 Dec. Status: discovery.
Nothing here is designed, and nothing is decided.*

The course in the screenshots shows an **Advanced** tile under *Add New Component*. The capture of 20 Aug had
nine tiles and no Advanced dropdown ([studio-authoring-parity.md](studio-authoring-parity.md); CHANGELOG entry of
that period, "this instance has no Advanced dropdown"). That capture was probably a course whose Advanced Module
List was empty: SCORM has always been added through that list, and the Google labs have been LTI components since
October. **TO CONFIRM:** whether Studio hides the Advanced tile when the list is empty.

```
Add New Component
Discussion · Legacy Library · Library Content (Beta) · Problem Bank (Beta) · Text · Open Response
Problem · Video · Drag and Drop · Advanced

Advanced →
AI Aptitude Test Generator · AI Document Import · AI Practice Questions · AI Problem Factory
Annotation · LTI · Poll · Role-Play Activity · Scorm module · Staff Graded Assignment · Survey
```

**The Advanced list is per course.** Each entry is a key in that course's *Advanced Module List* (Studio →
Settings → Advanced Settings). Another course can show a different list. **TO CONFIRM:** is this list set on
every SkillUp course, or only on the course that was demoed?

Legend: ✅ covered · 🟡 partial · ❌ missing · ❓ unknown, to confirm

---

## 1 · What each entry is

Six are public Open edX blocks. For three of them the behaviour below comes from their source code, read on 2
Dec. Five are not public: no XBlock with these names was found on GitHub, PyPI or the Open edX forums. They are
most likely a vendor's or SkillUp's own.

| Studio entry | Block | What the learner sees | Completion and grade | Our state |
|---|---|---|---|---|
| **Scorm module** | `scorm` (`openedx-scorm-xblock`, Overhang) | The package in the page or a pop-up window | The package reports it (`completion_status`, `success_status`, score). Opening it completes nothing. | ✅ Activity · SCORM, Ready for Dev ([activity-scorm.md](activity-scorm.md)) |
| **LTI** | ❓ probably `lti_consumer` (`xblock-lti-consumer`, whose default name is *LTI Consumer*); the key is TO CONFIRM | A launch, inline, modal or new window | A score only if the tool sends one back | ✅ Lab · third-party platforms, Ready for Dev ([lab-third-party-platforms.md](lab-third-party-platforms.md)) |
| **Staff Graded Assignment** | `edx_sga` (MIT ODL) | Upload a file; later the score, the instructor's comment and an annotated file from staff | Graded (`has_score`, maximum points, weight). Staff grade it by hand. A setting hides the score and shows only "Your submission has been graded". | 🟡 Described in the docs; **no screens**. Close to our ORA screens, but it is a different block with no rubric and no peer or self step. |
| **Poll** | `poll` (`xblock-poll`, OpenCraft) | One question, answer options (text and/or image), Submit, then optional feedback and the results bar chart | Completes on vote. **Not graded.** One submission by default; more are allowed only when results are private. | ❌ Nothing in the DS |
| **Survey** | `survey` (same package) | A matrix: several questions sharing one answer scale (radio grid), Submit, optional feedback and results | Same as Poll: completes on submit, not graded | ❌ Nothing in the DS. A matrix on 375 px is a real layout problem. |
| **Annotation** | `annotatable` (core, old) | A passage with highlighted spans; selecting one opens the instructor's comment | Not graded on its own | ❓ Open edX lists it among the old blocks it no longer maintains (*not supported, still renderable*, [edx-component-types-reference.md](edx-component-types-reference.md) §7); the Ulmo docs still explain how to add it. Recommendation: **ask the content team not to use it**, as with Legacy Library. |
| **AI Aptitude Test Generator** | ❓ not public | ❓ | ❓ | ❓ |
| **AI Document Import** | ❓ not public | ❓ The name suggests an authoring tool (a document turned into course content), which would leave no learner surface of its own. | ❓ | ❓ |
| **AI Practice Questions** | ❓ not public | ❓ The name suggests practice questions generated for the learner | ❓ | ❓ |
| **AI Problem Factory** | ❓ not public | ❓ The name suggests an authoring tool that generates Problem blocks; the learner would then see ordinary problems | ❓ | ❓ |
| **Role-Play Activity** | ❓ not public | ❓ An AI conversation in a role, if it does what the name says | ❓ | ❓ Our inventory has *Role Play* as **blocked, no edX equivalent** ([topic-types-inventory.md](topic-types-inventory.md); [OPEN-QUESTIONS](../02-content-types/OPEN-QUESTIONS.md) Q7, Q12). A tile now exists; what it does is **TO CONFIRM**. |

Sources read on 2 Dec 2026: `overhangio/openedx-scorm-xblock` (19.0.5), `open-craft/xblock-poll` (master of 6
Aug 2026), `mitodl/edx-sga` (master of 27 Oct 2026). The installed versions on our instance are **TO CONFIRM**.

## 2 · What this means for us

- **The rule still applies: Open edX based only** (28 Oct). Poll, Survey, SGA and Annotation are Open edX
  blocks. **Open question for Nelson:** do the five custom entries count as in scope because they are installed
  on our instance, or as *beyond Open edX* because they are not part of Open edX? Either way, before we design
  them we need to know what they do and who supports them.
- **The platform has no topic type for these.** The unit icon only knows problem, video and other (BR-43 to 46).
  A Poll or Survey unit, or a unit holding one of the custom blocks, shows as *other* (Reading) unless the Q10
  mapping covers them. The Q10 mapping is still open.
- **"Blocked" is now out of date for Role Play.** Do not mark it unblocked yet: it is unblocked only once we know
  what the block does.
- **The AI authoring tools probably need no learner design.** If AI Problem Factory and AI Document Import only
  produce ordinary content, the learner sees what we already have (Problem, Text). That has to be confirmed, not
  assumed.

## 3 · What to ask, to identify the five custom entries

One message gets all of it (Nelson sends it):

1. The raw **Advanced Module List** of that course (Studio → Settings → Advanced Settings), so we have the block
   keys and not only the display names.
2. For each of the five custom entries: who built it, and a **screenshot of what the learner sees** (LMS, not
   Studio).
3. For each: does it complete the unit, and does it send a grade?
4. Is the Advanced list set on every SkillUp course, or only on this one?
5. Which of the eleven entries will the content team actually use in Phase 1 courses?

## 4 · Proposed order (Nelson decides)

1. **Survey and Poll:** public and documented (mobile app: Survey yes, Poll no per the Open edX table, TO CONFIRM), with a real layout problem to solve (the matrix). Spec: [poll-survey.md](poll-survey.md). One
   DS family covers both: question, option row with an optional image, results bar, feedback, submitted state.
2. **Staff Graded Assignment:** check it against the ORA screens and decide whether it gets its own states
   (upload, *awaiting grading*, graded with comment and annotated file, hidden score).
3. **The five custom entries:** once the answers in §3 arrive. Role-Play Activity first if it has a learner
   surface, since it was one of the three "blocked" Coursera types.
4. **Annotation:** no design. Tell the content team not to use it, unless they say they need it.

## 5 · Not covered here

Discussion, Legacy Library, Library Content, Problem Bank, Text, Open Response, Problem, Video and Drag and Drop
are unchanged since [studio-authoring-parity.md](studio-authoring-parity.md).
